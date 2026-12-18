## Kakon Ray

**DevOps & Infrastructure Engineer** · Platform Engineering · Kubernetes · Automation

I build, automate and operate production infrastructure: Kubernetes clusters, infrastructure as code, CI/CD, and the
data center and disaster recovery environments underneath them. I'm a DevOps Engineer III at Polygon Technology,
supporting production fintech workloads.

I came to DevOps from ISP and IIG network operations, so when a system fails I can follow it from the application
down to the packet path.

[`$ man kakon_ray`](https://kakon-portfolio.vercel.app)

### Current focus

- **Platform engineering on Kubernetes**: building clusters and running them day to day
- **Infrastructure as code**: Terraform and Ansible, so environments are rebuilt from code, not repaired by hand
- **Delivery**: CI/CD pipelines and GitOps-style rollouts
- **Observability**: metrics and logs that explain a failure, including for GPU model serving
- **Learning in public**: machine learning for infrastructure reliability, in [nexusops](https://github.com/KakonCSE/nexusops)

### Technical areas

| Area | What I work on |
| --- | --- |
| DevOps | CI pipelines that build, push and roll out container images; GitOps delivery |
| Kubernetes | Building and operating clusters: vanilla Kubernetes, RKE2, K3s, Talos Linux |
| Infrastructure | IaC for VM fleets and hosts, Linux administration, DC and DR environments |
| Observability | Metrics, logs and alerting with Prometheus, Grafana, Loki and ELK |
| AI infrastructure | GPU hosts for containerized inference, and observability for model serving |
| Networking | Routing, switching and network security: the layer most incidents eventually reach |

### Stack

```yaml
platform: [ kubernetes, rke2, k3s, talos-linux, helm, kustomize ]
delivery: [ github-actions, docker, gitops ]
iac:      [ terraform, ansible, packer ]
systems:  [ linux, debian, rhel, vmware-esxi, proxmox ]
observe:  [ prometheus, grafana, loki, elk, zabbix ]
ai-infra: [ nvidia-gpu, container-toolkit, torchserve ]
network:  [ bgp, ospf, fortigate, f5-big-ip, mikrotik ]
code:     [ bash, python, go ]
```

### Selected projects

**[kakon-portfolio](https://github.com/KakonCSE/kakon-portfolio)** · TypeScript · [live site](https://kakon-portfolio.vercel.app)  
My portfolio, written as a Unix man page. Statically generated Next.js, keyboard-driven navigation, and sanitized
case studies on Kubernetes, infrastructure as code, DC/DR and an edge WAF.

**[Learn-container-networking](https://github.com/KakonCSE/Learn-container-networking)** · Linux  
Nine hands-on labs on the Linux networking underneath containers: network namespaces, veth pairs, bridges, egress
through NAT, and routing between namespaces.

**[nexusops](https://github.com/KakonCSE/nexusops)** · Python · in progress  
A lab platform for applying machine learning to infrastructure telemetry: anomaly detection and SLO-breach prediction.
So far: a reproducible synthetic telemetry generator, non-ML baseline detectors, ADRs and data tests.

**[go-for-devops](https://github.com/KakonCSE/go-for-devops)** · Go  
Small Go command-line tools for operations checks, such as IP validation and TCP port reachability, written while
learning Go for tooling.

### Engineering interests

- **Reliability**: failure domains, redundancy, and rollback paths tested before they are needed
- **Automation**: repeatable builds over hand-tuned servers
- **Observability**: signals that explain a failure, not just announce it
- **Security**: segmentation, least privilege, and no secrets in Git
- **Resilience**: DC/DR design, and runbooks someone else can follow at 3 a.m.

### Connect

[Portfolio](https://kakon-portfolio.vercel.app) · [LinkedIn](https://www.linkedin.com/in/imkakon/) · [GitHub](https://github.com/KakonCSE)
