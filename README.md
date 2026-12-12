# Awesome-Cloud-Operations-Automation

<p align="center">
  <img src="assets/banner.svg" alt="Awesome Cloud Operations Automation Banner — IaC, GitOps, FinOps & AIOps" width="100%" />
</p>

## Top Cloud Operations Automation Tools Ecosystem

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-Operations-Automation/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Cloud-Operations-Automation?style=flat-square" alt="Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-Operations-Automation/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Cloud-Operations-Automation?style=flat-square" alt="Forks"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-Operations-Automation/issues"><img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Cloud-Operations-Automation?style=flat-square" alt="Issues"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-Operations-Automation/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Cloud-Operations-Automation?style=flat-square" alt="License"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-Operations-Automation/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

---

# 🚀 Awesome Cloud Operations Automation

> 🌟 A curated directory of leading Cloud Operations Automation platforms, IaC Orchestration & GitOps CI/CD suites, Autonomous Incident Remediation & Kubernetes FinOps optimizers, and open-source automation (`Ansible`, `OpenTofu`, `Argo CD`, `Flux`, `Atlantis`, `Karpenter`, `Keptn`, `Robusta`, `Cloud Custodian`, `Semaphore`) repositories.

---

## 📌 Overview

Modern **Cloud Operations Automation** eliminates manual ticket-driven cloud administration—uniting **declarative Infrastructure-as-Code (IaC) orchestration**, **GitOps continuous delivery & progressive canary rollouts**, **autonomous incident remediation & AIOps runbooks**, and **real-time Kubernetes/cloud cost & resource rightsizing**.

This repository tracks the modern Cloud Operations Automation landscape across two distinct layers:
- ☁️ **SaaS / Hosted Platforms**: Enterprise cloud automation, IaC orchestration, autonomous incident response, and AI-powered cloud optimization platforms (e.g., IBM Turbonomic, HashiCorp Terraform Cloud / HCP Terraform, Dynatrace Cloud Automation, GitLab Ultimate / Dedicated, Harness, NVIDIA Run:ai / Shoreline.io, Pulumi Cloud, Spacelift, CAST AI, env0).
- 🛠️ **Open-Source GitHub Projects**: Declarative IaC & configuration management (`OpenTofu`, `Ansible`, `Pulumi`, `AWX`, `Semaphore UI`), GitOps & progressive delivery (`Argo CD`, `Argo Rollouts`, `Flux`, `Atlantis`, `Terramate`), Kubernetes auto-scaling & FinOps (`Karpenter`, `KEDA`, `Goldilocks`, `OpenCost`, `Cloud Custodian`), and autonomous incident remediation (`Keptn`, `Robusta`, `Keep`, `Rundeck`).

---

## 📑 Table of Contents

- [💡 Core Cloud Operations Automation Concepts](#-core-cloud-operations-automation-concepts)
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
  - [Top Open-Source Repositories (Ranked by Stars)](#-top-open-source-repositories-ranked-by-stars)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚖️ Disclaimer](#️-disclaimer)

---

## 💡 Core Cloud Operations Automation Concepts

| Concept / Pillar | Full Form / Mechanism | Primary Focus |
|:---|:---|:---|
| **IaC Orchestration & Drift Remediation** | Declarative `HCL / YAML / SDK` Pipelines + `OPA` Policy Guardrails | 🏗️ Automating multi-cloud provisioning, pull-request plan previews, RBAC approvals, and continuous drift detection. |
| **GitOps & Progressive Release Automation** | Continuous Reconciliation (`Argo CD`, `Flux`) + SLO Canary Gates | 🚀 Automatically promoting or rolling back cloud deployments based on real-time Prometheus/Datadog/Dynatrace SLO metrics. |
| **Autonomous Remediation & FinOps Scaling** | Event-Driven Runbooks (`AIOps`) + Bin-Packing Node Autoscaling (`Karpenter`) | ⚡ Self-healing production incidents without human paging while dynamically rightsizing compute and Spot instances in real time. |

---

## 📊 Sector Overview & Market Dynamics

> The global Cloud Operations Automation, IaC Orchestration, and Autonomous SRE software market exceeds **$21 billion+** in 2026 and is projected to surpass **$54 billion by 2033** (**14.5%+ CAGR**), driven by platform engineering standardization, AI-assisted incident remediation, and automated Kubernetes/GPU cost optimization. The sector is **moderately fragmented** across specialized Infrastructure-as-Code, GitOps, FinOps, and AIOps vendors rather than winner-take-all: commercial leaders (**NVIDIA Shoreline.io**, **IBM Turbonomic**, **HCP Terraform**, **Dynatrace**, **GitLab**, **Harness**, **Pulumi**) anchor enterprise workflows, while open-source engines (**Ansible**, **OpenTofu**, **Argo CD**, **Atlantis**, **Karpenter**, **KEDA**, **OpenCost**, **Robusta**) power self-hosted cloud automation at scale.

---

## ☁️ SaaS / Hosted Platforms

Below is a detailed comparison of commercial Cloud Operations Automation, IaC Orchestration, Autonomous Remediation, and Kubernetes Optimization platforms. Platforms are **sorted by size (market cap/valuation/parent scale, descending)**:

| Product | Company Size (Valuation / Funding / Scale) | Focus & Core Features | Supported Stacks & Automation Capabilities | Pricing & Starting Tiers | Free Tier & Free Trial Limits |
|:---|:---|:---|:---|:---|:---|
| **[NVIDIA Shoreline.io](https://shoreline.io)** | **~$3T+ Parent Market Cap** (NASDAQ: NVDA; $100M acquisition) | ⚡ Autonomous incident debugging and fleet-wide cloud remediation platform executing real-time Linux/Kubernetes diagnostics and auto-heal actions. | Kubernetes, AWS, Azure, GCP, Linux fleets, Datadog, PagerDuty, Prometheus alarms | **Quote-based** (Enterprise subscription metered by managed cloud hosts and Kubernetes nodes) | **No permanent free tier**; tailored interactive fleet automation demo & PoC upon enterprise inquiry |
| **[IBM Turbonomic](https://ibm.com)** | **~$200B+ Parent Market Cap** (NYSE: IBM; $1.5B+ acquisition) | 🔵 AI-powered Application Resource Management (ARM) automating real-time cloud VM, container, and database sizing without performance degradation. | AWS, Azure, GCP, Kubernetes/OpenShift, VMware, Databases; Automated scaling & placement actions | **Quote-based** (Metered by managed virtual machines, vCPUs, or Kubernetes worker nodes) | **No permanent free tier**; **30-day free trial** with automated cloud optimization assessment |
| **[HCP Terraform (Terraform Cloud)](https://hashicorp.com)** | **~$200B+ Parent Market Cap** (IBM / HashiCorp $6.4B acquisition) | 💜 Managed Infrastructure-as-Code collaboration, remote state locking, private module registry, drift detection, and Sentinel/OPA policy enforcement. | Terraform, OpenTofu, AWS, Azure, GCP, OCI, Kubernetes, 4,000+ cloud providers | **Resource-based** (Standard tier starting around **$0.00014/hour per managed resource**; Plus & Enterprise) | **Permanent Free Tier**: Free forever up to **500 managed resources** with remote state & VCS runs |
| **[Dynatrace Cloud Automation](https://dynatrace.com)** | **~$15B–$18B+ Public Market Cap** (NYSE: DT) | 🧠 AI-driven release validation, SLO quality gates, and event-driven auto-remediation triggered by Davis causal AI root-cause detection. | Kubernetes, AWS, Azure, GCP, Argo CD, Keptn, Jenkins, GitHub Actions, ServiceNow | **$0.03/workflow-hour** (Automation Workflows under DPS; Full-Stack Monitoring **$0.01/memory-GiB-hour**, 4 GiB min; Infrastructure **$0.04/host-hour**) | **No permanent free tier**; **15-day full-platform free trial** with automated SLO & workflow engine |
| **[GitLab (CI/CD & GitOps Automation)](https://gitlab.com)** | **~$9B–$11B+ Public Market Cap** (NASDAQ: GLTB) | 🦊 Unified DevSecOps platform combining Git repositories, CI/CD pipelines, Kubernetes GitOps agent, Terraform state, and Duo AI automation. | Kubernetes, AWS, Azure, GCP, Terraform/OpenTofu, Ansible, Docker, Auto DevOps | **$29/user/month** (Premium tier; Ultimate & GitLab Dedicated custom-quoted for enterprise compliance) | **Permanent Free Tier**: **5 GB storage**, **400 compute minutes/month**, & unlimited private repos free forever |
| **[Harness](https://harness.io)** | **$3.7B Valuation** ($425M+ raised, private unicorn) | 🟦 AI-native Software Delivery & Cloud Operations platform uniting CI/CD, IaC Management (IaCM), Chaos Engineering, Feature Flags, and Cloud Cost Management. | Kubernetes, AWS, Azure, GCP, OpenTofu, Terraform, Helm, Argo CD, Datadog/Prometheus | **$25/developer/month** (Team plans for CI/CD/IaCM; Enterprise custom-quoted by services/cloud spend) | **Permanent Free Tier**: Free forever for up to **5 developers** across CI, CD, IaCM & Feature Flags |
| **[Pulumi Cloud](https://pulumi.com)** | **~$300M+ Est. Valuation** ($98M+ raised, Series C; NEA & Madrona) | 🟣 Universal Infrastructure-as-Code platform enabling teams to automate cloud ops in TypeScript, Python, Go, C#, and YAML with Pulumi ESC secrets. | AWS, Azure, GCP, OCI, Kubernetes, Cloudflare, 150+ providers; Drift detection & Insights | **$40/month** (Team plan for up to 10 members + usage credits; Enterprise custom-quoted) | **Permanent Free Tier**: **Individual edition** free forever with unlimited deployments & state storage |

---

## 🛠️ Open-Source GitHub Projects

### ⭐ Top Open-Source Repositories (Ranked by Stars)

| Repository | GitHub_Stars | Category | Description & Cloud Operations Capabilities |
|:---|:---|:---|:---|
| **[Ansible](https://github.com/ansible/ansible)** | [![GitHub_Stars](https://img.shields.io/github/stars/ansible/ansible?style=social&color=white)](https://github.com/ansible/ansible/stargazers) | ⚙️ Config Management & Automation | Agentless IT & cloud automation engine for configuration management, application deployment, and multi-cloud orchestration via YAML playbooks. |
| **[OpenTofu](https://github.com/opentofu/opentofu)** | [![GitHub_Stars](https://img.shields.io/github/stars/opentofu/opentofu?style=social&color=white)](https://github.com/opentofu/opentofu/stargazers) | 🏗️ Infrastructure as Code | Open-source, Linux Foundation-backed fork of Terraform for declarative multi-cloud provisioning, state encryption, and drift management. |
| **[Pulumi](https://github.com/pulumi/pulumi)** | [![GitHub_Stars](https://img.shields.io/github/stars/pulumi/pulumi?style=social&color=white)](https://github.com/pulumi/pulumi/stargazers) | 💻 Universal IaC | Infrastructure-as-Code SDK enabling cloud automation in TypeScript, Python, Go, C#, Java, and YAML across 150+ cloud providers. |
| **[Argo CD](https://github.com/argoproj/argo-cd)** | [![GitHub_Stars](https://img.shields.io/github/stars/argoproj/argo-cd?style=social&color=white)](https://github.com/argoproj/argo-cd/stargazers) | 🚀 GitOps Continuous Delivery | Declarative, GitOps continuous delivery tool for Kubernetes that automatically syncs cluster state with Git repositories. |
| **[Ansible AWX](https://github.com/ansible/awx)** | [![GitHub_Stars](https://img.shields.io/github/stars/ansible/awx?style=social&color=white)](https://github.com/ansible/awx/stargazers) | 🎛️ Automation Control Plane | Web-based UI, REST API, and task engine for Ansible providing RBAC, job scheduling, and centralized playbook execution. |
| **[Semaphore UI](https://github.com/semaphoreui/semaphore)** | [![GitHub_Stars](https://img.shields.io/github/stars/semaphoreui/semaphore?style=social&color=white)](https://github.com/semaphoreui/semaphore/stargazers) | 🖥️ Modern Automation UI | Lightweight web UI for running Ansible playbooks, Terraform/OpenTofu, Pulumi, and Bash scripts with RBAC and audit logs. |
| **[KEDA](https://github.com/kedacore/keda)** | [![GitHub_Stars](https://img.shields.io/github/stars/kedacore/keda?style=social&color=white)](https://github.com/kedacore/keda/stargazers) | 📈 Event-Driven Autoscaling | Kubernetes Event-driven Autoscaler that scales workloads to zero and back based on 60+ event sources (Kafka, Prometheus, SQS, etc.). |
| **[Atlantis](https://github.com/runatlantis/atlantis)** | [![GitHub_Stars](https://img.shields.io/github/stars/runatlantis/atlantis?style=social&color=white)](https://github.com/runatlantis/atlantis/stargazers) | 🔄 Terraform Pull Request Automation | Self-hosted GitOps automation for Terraform/OpenTofu that runs `plan` and `apply` directly from GitHub/GitLab/Bitbucket pull requests. |
| **[Flux](https://github.com/fluxcd/flux2)** | [![GitHub_Stars](https://img.shields.io/github/stars/fluxcd/flux2?style=social&color=white)](https://github.com/fluxcd/flux2/stargazers) | 🔁 GitOps Toolkit | CNCF Graduated GitOps operator for Kubernetes keeping clusters in sync with Git, Helm, and OCI repositories with automated image updates. |
| **[Karpenter](https://github.com/aws/karpenter-provider-aws)** | [![GitHub_Stars](https://img.shields.io/github/stars/aws/karpenter-provider-aws?style=social&color=white)](https://github.com/aws/karpenter-provider-aws/stargazers) | ⚡ Kubernetes Node Autoscaling | High-performance Kubernetes node lifecycle & bin-packing autoscaler that provisions right-sized EC2/Spot compute in seconds. |
| **[OpenCost](https://github.com/opencost/opencost)** | [![GitHub_Stars](https://img.shields.io/github/stars/opencost/opencost?style=social&color=white)](https://github.com/opencost/opencost/stargazers) | 💰 Kubernetes FinOps | CNCF vendor-neutral open-source cost monitoring tool for Kubernetes and cloud spend allocation across AWS, Azure, and GCP. |
| **[Rundeck](https://github.com/rundeck/rundeck)** | [![GitHub_Stars](https://img.shields.io/github/stars/rundeck/rundeck?style=social&color=white)](https://github.com/rundeck/rundeck/stargazers) | 🛠️ Runbook Automation | Self-service operations and incident remediation platform that turns complex scripts into safe, auditable automated runbooks. |
| **[Cloud Custodian](https://github.com/cloud-custodian/cloud-custodian)** | [![GitHub_Stars](https://img.shields.io/github/stars/cloud-custodian/cloud-custodian?style=social&color=white)](https://github.com/cloud-custodian/cloud-custodian/stargazers) | 🛡️ Cloud Governance & FinOps | CNCF rules engine for managing cloud accounts—enforcing security policies, tag compliance, and automated off-hours resource cleanup. |
| **[Robusta](https://github.com/robusta-dev/robusta)** | [![GitHub_Stars](https://img.shields.io/github/stars/robusta-dev/robusta?style=social&color=white)](https://github.com/robusta-dev/robusta/stargazers) | 🤖 Autonomous K8s Remediation | Open-source Kubernetes troubleshooting and AIOps auto-remediation platform that enriches Prometheus alerts with root-cause context. |

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Cloud-Operations-Automation&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Cloud-Operations-Automation&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Cloud Operations Automation**! 🙏 If you find this curated directory helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** it for your own reference
- 📢 **Sharing** it with your DevOps, SRE, and Platform Engineering teams
- ☕ **[Buying me a coffee / Sponsoring on GitHub](https://github.com/sponsors/ishandutta2007)**

---

## 🤝 How to Contribute

Contributions are welcome! Please open a Pull Request or Issue to suggest new **Cloud Operations Automation**, **IaC**, **GitOps**, **FinOps**, or **AIOps** tools, update pricing tiers, or refine descriptions.

---

## ⚖️ Disclaimer

All trademarks, product names, and logos belong to their respective owners. Pricing, valuation, and free-tier details are compiled from public sources and may change over time.
