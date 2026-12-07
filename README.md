# DevLog Mini Project

Devlog is a simple application that developers can use to log their work: they can define the feature they built, the time it took them to build it, and the project it belongs to. They can perform simple filtering operations on these logs, along with seeing a graph of their activity. You can see what it looks like by watching this video:

<p align="center">
  <a href="https://youtu.be/KPzq8D5KaaM">
    <img src="./assets/thumbnail.png" alt="Demo video" width="640">
  </a>
</p>

This application was deployed on an EC2 instance in AWS. The instance itself uses Docker compose to orchestrate the containers that run the application, and the infrastructure is set up through terraform and configured via Ansible. A basic structure of the architecture can be seen below:
![DevLog Architecture](assets/architecture_diagram.png)

For a more detailed overview of the architecture, read the  [architecture.md](infra/ARCHITECTURE.md). To learn about the setup commands of the architecture, you can read the [infrastructure README](infra/README.md).