# Cloud Native Infrastructure

Personal learning repository for the **Cloud Native Infrastructure** course at **TEK-UP**. It brings together course notes, practical labs, technical diagrams, configurations, and lab reports developed throughout the course.

The original practical lab assignments are available in the reference repository: [maymounabensaid/cloud-native-infra-labs](https://github.com/maymounabensaid/cloud-native-infra-labs).

**Author:** Hamza Arfaoui  
**Institution:** TEK-UP

---

## Repository Structure

```text
Infrastructures-Cloud-Natives/
├── README.md
├── Cours/
│   ├── 01-fondations-cloud-natif/
│   ├── 02-iaas-openstack/
│   ├── 03-keystone/
│   ├── 06-neutron/
│   └── 07-kubernetes/
├── TP/
│   ├── lab01/
│   ├── lab02/
│   ├── ...
│   └── lab09/
└── Compte_rendu/
    ├── lab02/
    ├── lab04/
    └── lab05/
```

| Directory | Description | Documentation |
|---|---|---|
| [`Cours/`](Cours/) | Course notes, technical explanations, and architecture diagrams. | [Course Index](Cours/README.md) |
| [`TP/`](TP/) | Assignments, practical exercises, configurations, and resources for Labs 01–09. | [Lab Index](TP/README.md) |
| [`Compte_rendu/`](Compte_rendu/) | Lab reports and supporting documentation for completed practical assignments. | [Reports Index](Compte_rendu/README.md) |

## Learning Objectives

This repository follows a practical learning path focused on understanding, deploying, and managing cloud native infrastructure.

The main topics covered include:

- **Cloud Native Fundamentals:** Understanding cloud native principles, architectures, and their evolution.
- **IaaS with OpenStack:** Exploring and deploying a private cloud infrastructure.
- **Identity Management with Keystone:** Understanding authentication, users, roles, and projects.
- **Networking with Neutron:** Managing virtual networks, subnets, routers, and security groups.
- **Container Orchestration with Kubernetes:** Exploring clusters, Pods, Deployments, and Services.

## Project Overview: Building a Cloud Native Infrastructure

The practical work follows a central project based on deploying a private **OpenStack cloud using DevStack on an AWS EC2 instance**.

This environment serves as a foundation for exploring the main layers of a cloud native platform:

1. **Infrastructure:** Compute, storage, and networking resources.
2. **Automation:** Infrastructure provisioning and resource management.
3. **Orchestration:** Deploying and managing containerized applications.
4. **Observability:** Monitoring infrastructure behavior and tracking system health.

## Technology Stack

| Domain | Technologies |
|---|---|
| Cloud Provider | AWS EC2 |
| IaaS Platform | OpenStack |
| OpenStack Deployment | DevStack |
| Infrastructure as Code | OpenTofu |
| Containerization | Docker |
| Container Orchestration | Kubernetes / k3s |

## Useful Resources

- [Original Practical Labs Repository](https://github.com/maymounabensaid/cloud-native-infra-labs)
- [OpenStack Official Documentation](https://docs.openstack.org/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Docker Documentation](https://docs.docker.com/)
- [OpenTofu Documentation](https://opentofu.org/docs/)

---

*This repository is continuously updated as the course progresses and new practical assignments are completed.*
