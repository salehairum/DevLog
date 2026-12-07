# DevLog Infrastructure Architecture

This document explains how the current DevLog infrastructure fits together and
why its AWS resources and access policies exist. It describes the configuration
in this repository; it is not a claim that every step is automated or that this
single-host design provides production-grade high availability.

For setup and operational commands, see the [infrastructure README](./README.md).

## At a glance

```text
Developer pushes application changes to main
                 │
                 ▼
      GitHub Actions workflow
      ├── exchanges GitHub OIDC token for an AWS role
      ├── builds changed frontend/backend images
      ├── pushes images to Amazon ECR
      ├── updates deployment.env with the published commit tags
      └── runs Ansible through the AWS SSM connection
                 │
                 ▼
      AWS Systems Manager Session Manager
      ├── transports Ansible commands to EC2
      └── uses a dedicated, private S3 bucket for file transfer
                 │
                 ▼
        EC2 instance in a public subnet
        ├── Docker Compose: frontend, backend, MongoDB
        ├── retrieves runtime secrets from Parameter Store
        └── pulls frontend/backend images from ECR
```

Terraform provisions the AWS resources and permissions. Ansible configures the
host and deploys the application onto it. GitHub Actions builds and publishes
application images. These are separate responsibilities so that application
releases do not need to recreate the underlying AWS infrastructure.

## Runtime request and data flow

The application runs as three Docker Compose services on one EC2 instance:

1. **Frontend** serves the built React application through Nginx. The instance
   publishes container port 80 as host port 80.
2. **Backend** runs the Python application under Gunicorn on port 5000. Nginx
   proxies `/api/` requests to the backend using the Compose service name. The
   backend port is exposed to the Compose network, not published on the host.
3. **MongoDB** is available to the other Compose services on the internal
   Compose network. Its port is not published on the host.

The backend also has a host bind mount for Chroma's persisted files, and MongoDB
uses the named Docker volume `mongo_data`. Both are local to the EC2 host.
Neither is, by itself, a backup or protection against loss of that host.

The deployed Compose definition is rendered from
[`ansible/templates/compose.yml.j2`](./ansible/templates/compose.yml.j2) into
`/opt/devlog/compose.yaml`. The frontend and backend images are stored in
Amazon ECR; application source is shipped in those images rather than copied
onto the instance.

## Identity and access: why OIDC and policies exist

AWS IAM policies answer two separate questions:

- A **trust policy** says *who can assume a role*.
- A **permissions policy** says *what an assumed role can do*.

Keeping these separate makes the identity boundary and granted capabilities
visible and independently reviewable.

### GitHub Actions to AWS: OIDC role

The `oidc` module registers GitHub's Actions OIDC issuer as an AWS IAM
OpenID Connect provider. The `github_oidc` module creates a role trusted by
that provider. The role trust conditions require both:

- The token audience to be `sts.amazonaws.com`, the AWS STS audience.
- The token subject to identify the configured repository and branch.

The workflow requests `id-token: write` and uses that identity to assume the
role with `AssumeRoleWithWebIdentity`. AWS issues temporary credentials for
the job. This avoids saving a long-lived AWS access key in GitHub secrets,
where it would be harder to limit its lifetime and rotation risk.

The branch/repository conditions are a meaningful security boundary: only a
matching GitHub Actions identity should be able to assume this role. Changes to
the configured owner, repository, or branch must stay aligned with the trust
policy.

### GitHub Actions role permissions

The role has policies for the operations the workflow and Ansible connection
need:

- **ECR publishing:** authorization-token access is account-wide as required
  by ECR, while image upload and repository operations are scoped to the ECR
  repositories Terraform creates.
- **Systems Manager sessions:** permits starting, resuming, terminating, and
  discovering SSM sessions for host management. The current policy uses `*` for
  resources for these session actions, rather than restricting them to the
  single instance.
- **Ansible SSM file transfer:** permits listing/locating the dedicated S3
  bucket and reading, writing, and deleting objects within it. The bucket is
  scoped to this purpose; the policy does not grant general S3 access.

The GitHub role does not have broad administrator permissions. Its purpose is
deployment-related access: publishing application images and accessing the
SSM-based host-management path.

### EC2 role and instance profile

The EC2 IAM role trusts the EC2 service. Terraform places that role in an
instance profile and attaches the profile to the server. AWS then provides
temporary role credentials to software running on the instance, without
putting access keys on disk.

The role receives:

- `AmazonSSMManagedInstanceCore`, so the SSM agent can register the instance
  and support Session Manager.
- `AmazonEC2ContainerRegistryReadOnly`, so Docker and the ECR credential
  helper can authenticate and pull private images.
- A custom Parameter Store read policy for the DevLog production parameter
  path, so the host can retrieve runtime configuration.

These are distinct from the GitHub role: GitHub pushes images and initiates
management sessions; the EC2 role pulls images and reads application
configuration.

## Terraform resources and their purposes

The root configuration in `terraform/` composes small modules. The modules
make resource responsibilities easier to understand and keep role, network,
image registry, and configuration resources separate.

### Terraform state bootstrap

`terraform-bootstrap/` creates the S3 bucket used by the main Terraform
configuration. It enables bucket versioning and server-side encryption. The
main backend uses that bucket for remote state and enables S3's native
lockfile (`use_lockfile = true`) so concurrent Terraform operations do not
silently overwrite one another. 

Bootstrap is separate because the main backend cannot use a bucket before that
bucket exists. Its own Terraform state is local, so it needs separate care and
backup. The bootstrap bucket currently has `force_destroy = true`; destroying
the bootstrap stack can therefore remove the bucket and its contents. 

Terraform state is operationally sensitive: it describes infrastructure and
may include provider-returned metadata. Protect access to the state bucket and
local bootstrap state accordingly.

### Network and EC2

The `ec2` module creates:

- A VPC with DNS support and hostnames.
- One public subnet in one configured availability zone.
- An internet gateway and a default route to it.
- A security group and an Ubuntu 24.04 EC2 instance with a public IP.

This is a deliberately direct, compact hosting topology: the server can reach
the internet to install packages, contact AWS services, and pull images without
a NAT gateway, and users can reach the frontend through the instance.

The security group allows inbound TCP 80 and 443 from anywhere. SSH is only
added when `allowed_ssh_cidr` is configured; its default is unset. Ansible is
configured to use SSM rather than SSH, so SSH is not required for the current
management path. The Nginx configuration in this repository listens on port
80.

### ECR image repositories

The `ecr` module creates a repository per configured application image name.
Image scanning is enabled on push. Tags are mutable in the current defaults,
which permits updating convenience tags such as `latest`. A lifecycle policy
retains a configured number of the newest tagged images to limit registry
storage growth.

The deployment uses commit-derived tags to identify releases; `latest` is
published as an additional convenience tag. Retention means older tagged
images may eventually expire, so ECR is not an indefinite archive of every
release.

### Parameter Store

The `parameter_store` module creates three `SecureString` parameters:

- `/devlog/production/backend/env`
- `/devlog/production/frontend/env`
- `/devlog/production/backend/firebase-service-account`

Terraform creates the parameter names, but uses placeholder values and
ignores later value changes. The actual runtime contents are populated
separately; the configuration files and service-account material should not be
committed to the repository. 

During deployment, Ansible retrieves the parameter contents with decryption
enabled, writes them to the host with restrictive file permissions, and marks
the retrieval and file-writing tasks `no_log` to reduce secret exposure in
Ansible output. The files are then supplied to the containers as runtime
configuration. This keeps application secrets out of the image build and
source repository, but the plaintext files still exist on the EC2 filesystem
while the application is deployed.

### S3 bucket for Ansible transfers

The `ansible_ssm_bucket` module creates a separate S3 bucket used by the
Ansible AWS SSM connection plugin for file transfers. It blocks public access
and enables AES-256 server-side encryption.

### Terraform module map

| Module | Main responsibility |
| --- | --- |
| `oidc` | Register GitHub Actions as an AWS OIDC identity provider |
| `github_oidc` | Create the GitHub Actions role, trust conditions, and CI/Ansible permissions |
| `iam` | Create the EC2 role and instance profile |
| `ec2` | Create the VPC, public subnet, routing, security group, and instance |
| `ecr` | Create image repositories, scanning configuration, and image retention |
| `parameter_store` | Create SecureString parameter paths for application configuration |
| `ansible_ssm_bucket` | Create the private S3 transfer bucket for Ansible over SSM |

## Ansible responsibilities and scope

Ansible is split into machine setup and application deployment because these
have different lifecycles.

### Bootstrap playbook

[`ansible/bootstrap.yml`](./ansible/bootstrap.yml) prepares a new Ubuntu
instance. It installs system prerequisites, AWS CLI v2, Docker Engine, the
Docker Compose and Buildx plugins, and the ECR credential helper. It enables
Docker, creates `/opt/devlog`, configures the helper for root's Docker client,
and verifies the installed tools.

The ECR credential helper uses the instance profile's temporary AWS
credentials to authenticate Docker pulls; no static ECR password is written to
the host. Bootstrap is for initial host setup or recovery, not for every code
release.

### Deploy playbook

[`ansible/deploy.yml`](./ansible/deploy.yml) retrieves the runtime parameters,
writes the backend/frontend environment files and Firebase service-account
file, renders the Compose template, pulls the requested images, starts or
updates the services, and prunes old local Docker images. Compose restart
policies allow containers to restart when Docker or the instance restarts.

Ansible connects through the `amazon.aws.aws_ssm` connection plugin. This
avoids requiring SSH for normal management. The instance must be registered
and online in Systems Manager, and the operator/controller needs AWS
permissions plus access to the configured transfer bucket.

## Image build versus deployment

The GitHub Actions workflow:

1. Runs on pushes to `main` that change the backend or frontend paths, and can
   also be started manually.
2. Reads the last published tags from [`deployment.env`](../deployment.env),
   then detects which application components need rebuilding from the changed
   files.
3. Assumes the GitHub OIDC role and logs in to ECR.
4. Builds and pushes only the changed component images, tagged with both
   `latest` and the short commit SHA.
5. Updates the matching `BACKEND_IMAGE_TAG` or `FRONTEND_IMAGE_TAG` entry in
   `deployment.env` and commits that file when a tag changed.
6. Installs Ansible, the AWS Session Manager plugin, and the required
   collections on the GitHub Actions runner.
7. Reads both deployment tags and runs `ansible-playbook deploy.yml`, supplying
   `backend_tag` and `frontend_tag`. Ansible renders the ECR-backed Compose
   template on EC2 and starts or updates the containers.

The tags in `deployment.env` are the deployment state shared between CI and
Ansible. A manual workflow run compares against the previous commit, while a
push compares against `github.event.before`; an unchanged component is not
rebuilt or modified. The root `compose.yml` is not the source of deployed ECR
tags: it contains the setup that was originally run locally, and EC2 receives
`infra/ansible/templates/compose.yml.j2` rendered from the commit-derived tags.
