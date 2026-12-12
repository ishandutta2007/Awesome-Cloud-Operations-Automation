# Awesome-Cloud-Operations-Automation

## Top Cloud Operations Automation Tools Ecosystem

<p align="center">
  <a href="https://github.com"><img src="https://shields.io✔-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg"><img src="https://shields.io" alt="Discord" /></a>
  <img src="https://shields.io" alt="Stars"/>
  <img src="https://shields.io" alt="Forks"/>
  <img src="https://shields.io" alt="Issues"/>
  <img src="https://shields.io" alt="License"/>
  <img src="https://shields.io" alt="PRs Welcome"/>
  <a href="https://github.com"><img alt="GitHub followers" src="https://shields.io" /></a>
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

> The global Cloud Operations Automation, IaC Orchestration, and Autonomous SRE software market exceeds **$21 billion+** in 2026 and is projected to surpass **$54 billion by 2033** (**14.5%+ CAGR**), driven by platform engineering standardization, AI-assisted incident remediation, and automated Kubernetes/GPU cost optimization. Commercial leaders (**IBM Turbonomic**, **HCP Terraform**, **Dynatrace**, **GitLab**, **Harness**, **Shoreline.io**, **Pulumi**, **Spacelift**, **CAST AI**, **env0**) anchor enterprise workflows, while open-source engines (**Ansible**, **OpenTofu**, **Argo CD**, **Atlantis**, **Karpenter**, **KEDA**, **Keptn**, **Robusta**) power self-hosted cloud automation at scale.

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
