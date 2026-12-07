# DevLog Infrastructure Overview
To read the full infrastructure setup, check [architecture.md](./ARCHITECTURE.md).

# 1. Terraform Bootstrap

The `terraform-bootstrap/` configuration creates the S3 bucket used for the main Terraform state.

## Run it

```bash
cd infra/terraform-bootstrap

terraform init
terraform plan
terraform apply
```

After the bucket has been created, the main Terraform configuration can use it as its backend.

Do not destroy this bucket during normal infrastructure testing.

---

# 2. Main Terraform Infrastructure

The main Terraform configuration is in:

```text
infra/terraform/
```

It uses the S3 bucket created by the bootstrap as its backend.

Initialize it with:

```bash
cd infra/terraform

terraform init
```

Review the infrastructure:

```bash
terraform plan
```

Apply it:

```bash
terraform apply
```

The main Terraform configuration provisions the AWS infrastructure required by DevLog.

# 3. Parameter Store

DevLog stores runtime configuration in AWS Systems Manager Parameter Store.

The current parameters are:

```text
/devlog/production/backend/env
/devlog/production/frontend/env
/devlog/production/backend/firebase-service-account
```

All three are stored as `SecureString` parameters.

---

# 4. Populate Parameter Store

The file:

```text
terraform/populate-parameters.sh
```

populates the Parameter Store values from the local DevLog configuration files.

Make it executable if necessary:

```bash
chmod +x populate-parameters.sh
```

Run it from:

```text
infra/terraform/
```

with the project name:

```bash
./populate-parameters.sh devlog
```

The script reads:

```text
../../backend/.env
../../frontend/.env
../../backend/firebase-service-account.json
```

and uploads them to Parameter Store.

Use the script again whenever these local configuration values need to be updated.

---

# 5. Ansible Setup

Ansible is used for configuring and deploying the EC2 instance.

From:

```bash
cd infra/ansible
```

activate the environment:

```bash
source .venv/bin/activate
```

Verify connectivity:

```bash
ansible devlog -m ansible.builtin.ping
```

A successful result should contain:

```text
"ping": "pong"
```

The required Ansible collections are defined in:

```text
requirements.yml
```

---

# 6. Ansible Bootstrap

The file:

```text
ansible/bootstrap.yml
```

is responsible for preparing a new EC2 instance.

Run it with:

```bash
cd infra/ansible

ansible-playbook bootstrap.yml
```

This is machine setup rather than application deployment.

---

# 7. Ansible Deployment

The file:

```text
ansible/deploy.yml
```

is responsible for deploying the DevLog application.

It is separate from `bootstrap.yml`.

The intended flow is:

```text
GitHub Actions
      │
      ├── build backend image
      ├── build frontend image
      ├── push images to ECR
      │
      └── provide commit SHA tags
              │
              ▼
         deploy.yml
              │
              ├── retrieve runtime configuration
              ├── render compose.yaml
              ├── pull images
              └── start/update containers
```

---

# 8. EC2 Deployment Layout

After deployment, the EC2 should contain approximately:

```text
/opt/devlog/
├── compose.yaml
│
├── backend/
│   ├── .env
│   ├── firebase-service-account.json
│   └── chroma_persist/
│
└── frontend/
    └── .env
```

The application source code itself is **not copied to EC2**.

It is already contained in the Docker images stored in ECR.

MongoDB data is stored in the Docker volume:

```text
mongo_data
```

---

# 9. Destroying Infrastructure

To remove the main DevLog infrastructure:

```bash
cd infra/terraform

terraform destroy
```

This destroys resources managed by the main Terraform state.

The Terraform state bucket created by `terraform-bootstrap` remains.

The bootstrap should only be destroyed deliberately when the Terraform backend is no longer needed.

---

# Quick Reference

## Bootstrap Terraform

```bash
cd infra/terraform-bootstrap
terraform init
terraform plan
terraform apply
```

## Main Terraform

```bash
cd infra/terraform
terraform init
terraform plan
terraform apply
```

## Populate Parameters

```bash
cd infra/terraform
./populate-parameters.sh devlog
```

## Test Ansible

```bash
cd infra/ansible
source .venv/bin/activate
ansible devlog -m ansible.builtin.ping
```

## Bootstrap EC2

```bash
ansible-playbook bootstrap.yml
```

## Deploy Application

```bash
ansible-playbook deploy.yml
```

The deployment should eventually be triggered automatically by GitHub Actions after new Docker images are pushed to ECR.
