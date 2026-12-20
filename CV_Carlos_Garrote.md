# CARLOS GARROTE

**Cloud & Infrastructure Engineer — DevOps / SRE trajectory**

cgarrote92@gmail.com | cgarrote.cc | github.com/garrotini | linkedin.com/in/garrotini | Lisbon, Portugal

---

## SUMMARY

Emerging cloud/infrastructure engineer with a C/C++ foundation from 42 Lisboa, targeting DevOps/SRE roles. Hands-on experience running Linux-based container stacks, automating deployments with GitHub Actions, and provisioning infrastructure with Terraform on AWS and Proxmox. Currently deepening AWS and Kubernetes skills through home-lab and challenges.

## SKILLS

- **Infrastructure:** Linux, Docker, Docker Compose, Networking, TLS/HTTPS, SSH, VPN (Tailscale), UFW (Firewall), Self-Hosting, Automation, Shell Scripting, Systemd
- **Languages:** C, C++, Bash, Python
- **CI/CD:** GitHub Actions, GitHub Pages, Hugo
- **Tools:** git, make, tmux, vim, rsync, ollama, openCode
- **Currently learning:** Terraform, Podman, Kubernetes, AWS
- **Languages (spoken):** Portuguese (native), English (fluent), Spanish (fluent)

## PROJECTS

### Atomity HQ devops-challenge — AWS Terraform + Kubernetes App Deploy | [github.com/garrotini/devops-challenge](https://github.com/garrotini/devops-challenge/tree/intern-task-terraform)
- Take-home challenge for Atomity HQ: containerized a Python HTTP service (Dockerfile, Kubernetes Deployment/Service with readiness and liveness probes), then provisioned an AWS EC2 host that boots the same image via cloud-init as a systemd-managed container

### homelab-tf — Terraform-Managed Proxmox Lab | Terraform, Proxmox, Cloud-Init | github.com/garrotini/homelab-tf
- Built a Terraform module (bpg/proxmox provider) that clones cloud-init templates into three enterprise Linux VMs — AlmaLinux, openSUSE, Ubuntu Server — with DHCP networking and SSH key injection

### inception — Containerized Web Infrastructure | Docker, Compose, NGINX | github.com/garrotini/inception
- Built a from-scratch WordPress/NGINX/MariaDB stack for 42: 8 containers on custom Alpine Dockerfiles, including Redis, Adminer and Portainer
- Published only 443 (TLS 1.2/1.3); bridge-network DNS isolates the DB and credentials live in Docker secrets

### cgarrote.cc — Automated Site Deployment | Hugo, GitHub Actions, GitHub Pages | cgarrote.cc
- Push to main builds and deploys the Hugo site to GitHub Pages through GitHub Actions; custom domain with enforced HTTPS, Hugo version pinned so CI matches local

### minishell — Unix Shell in C | C, POSIX | github.com/garrotini/minishell
- 42 school group project: built the lexer and parser of a simplified Bash clone — pipelines, redirections, heredocs, expansion, quoting, signals
- Working knowledge of process management, file descriptors and exit-code semantics, the core of Linux service behavior

## EXPERIENCE

**Musician — Double Bass, Electric Bass, Composition** | Freelance | Portugal & International | Holland America Line | 2010–Present
- Self-employed contractor for 15+ years: negotiated bookings, logistics and scheduling across hundreds of gigs and international tours; performed nightly cruise-ship shows with no retakes, held on-call safety duties, and composed and arranged for instrumental ensembles

**Music Teacher & Artistic Coordinator** | Schools in Sintra, Amadora, Coimbra | Festival Internacional de Música de Setúbal | 2020–Present
- Delivered music education across multiple schools and conservatoires, adapting methods to each group
- Coordinate a multi-school creative program end to end: composed and arranged 60+ songs with 3rd/4th grade students, directed the final show at Fórum Luísa Todi, and manage the creative process for 250+ students yearly

## EDUCATION

**42 LISBOA** | Lisbon — 2024–Present
Software engineering Common Core: C, C++, Linux/system administration, networking, group projects under peer evaluation

**ESMAE — Instituto Politécnico do Porto** | 2012–2016
Bachelor of Music — Jazz Double Bass
