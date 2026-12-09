## Simon Bergerard

Sysadmin / DevOps engineer based in France. Day to day I look after
Debian and Ubuntu servers, write Ansible, maintain CI/CD pipelines and run monitoring.
I'm working toward Cloud / SRE roles, and this GitHub is where I build the things I
don't get to build at work yet.

Some of what I've done recently at work:

- migrated a fleet of hypervisors from one Zabbix server to another, one host at a
  time, with a backup and an Ansible dry-run before every change
- prepared a Bitbucket SSH hostname change across repositories and Ansible-managed
  servers, rolled out environment by environment (test first)
- containerised and deployed a PHP application stack with Docker Compose and a
  scripted, rollback-able deploy

### Projects

| Repo | What it covers |
| --- | --- |
| [ansible-debian-baseline](https://github.com/Crypt0Dock/ansible-debian-baseline) | Hardened, monitored Debian/Ubuntu baseline. Roles tested with Molecule on two distros. |
| [homelab-observability](https://github.com/Crypt0Dock/homelab-observability) | Prometheus, Grafana, Loki and Alertmanager with SLOs, burn-rate alerts and runbooks. |
| [k8s-gitops-delivery](https://github.com/Crypt0Dock/k8s-gitops-delivery) | Commit to Kubernetes: tested app, scanned image, Helm chart, Argo CD on k3d. |

The three fit together: the Ansible roles build the hosts, the observability stack
watches them, and the delivery pipeline ships an app that it also scrapes.

### Tools

Linux (Debian/Ubuntu) · Bash · Python · Ansible · Docker / Compose · GitHub Actions ·
Bitbucket Pipelines · Zabbix · Prometheus · Grafana · Kubernetes (k3s) · Helm · Argo CD

Currently learning: Terraform and AWS.

### Contact

[LinkedIn](https://www.linkedin.com/in/simonbergerard/)
