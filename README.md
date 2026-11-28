# devops-lab

Documentation technique et automatisation des procédures DevOps (infrastructure, déploiement et exploitation).

## Architecture actuelle

La VM Hetzner héberge les services socles (Docker, PostgreSQL avec `pgvector` et Apache Airflow) ainsi que deux applications connectées via le réseau Docker `app-network`, exposées en HTTPS via Cloudflare Tunnel (`cloudflared`). 

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                        HETZNER CLOUD VM                                 │
│  (Ubuntu LTS / SSH / UFW / Cloudflare Tunnel -> *.johnnyplaton.com)     │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │                     DOCKER NETWORK (app-network)                  │  │
│  │                                                                   │  │
│  │   ┌───────────────────────────┐    ┌──────────────────────────┐   │  │
│  │   │ PostgreSQL + pgvector     │◄───┤ Apache Airflow           │   │  │
│  │   │ (Base partagée)           │    │ (Orchestration / DAGs)   │   │  │
│  │   └─────────────┬─────────────┘    └──────────────────────────┘   │  │
│  │                 │                                                 │  │
│  │       ┌─────────┴─────────┐                                       │  │
│  │       ▼                   ▼                                       │  │
│  │  ┌─────────┐         ┌─────────┐                                  │  │
│  │  │  App 1  │         │  App 2  │  (ex: DriveLocal)                │  │
│  │  └─────────┘         └─────────┘                                  │  │
│  └───────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────┘
```

## Gestion via Ansible

L'ensemble de la configuration et du déploiement des composants sur la VM est désormais centralisé dans le dossier `ansible/` (rôles, playbooks et variables) afin de garantir la reproductibilité et d'éviter de maintenir des procédures manuelles obsolètes :

* **Socle Docker (`roles/docker`) :** installation et configuration de Docker et du réseau `app-network`.
* **Base de données (`roles/postgres`) :** déploiement et configuration de PostgreSQL (avec `pgvector`), gestion des volumes persistants et des bases/utilisateurs partagés.
* **Orchestration (`roles/airflow`) :** déploiement d'Apache Airflow connecté à la base PostgreSQL partagée.
* **Applications (`roles/apps/...`) :** déploiement et configuration des deux applications hébergées sur la VM (les détails précis sont à consulter directement dans les rôles et tâches Ansible, qui seront complétés au fil des évolutions).

> **Note :** Pour le détail exact de la configuration et des paramètres, se référer directement au dossier `ansible/`.

## Structure du dépôt

```text
devops-lab/
├── ansible/
│   ├── inventory/
│   │   └── hosts.yaml
│   ├── roles/
│   │   ├── docker/
│   │   ├── postgres/
│   │   ├── airflow/
│   │   └── apps/
│   └── site.yaml
├── docs/
│   └── 01-provisioning-vm.md     # Création de la VM, SSH, pare-feu (UFW) et sécurité
└── README.md
```

## Documentation 

* `docs/01_provisioning_vm.md` : création de la VM Hetzner, configuration SSH, pare-feu (UFW) et durcissement initial. Les procédures liées à Docker, PostgreSQL et Airflow sont désormais portées par `ansible/`.

* `docs/02_cloudflare_tunnel.md` : Description routage via clouflare.