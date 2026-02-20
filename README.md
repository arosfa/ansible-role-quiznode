# ansible-role-quiznode

Rôle Ansible pour déployer l'application **quiz-ansible** (Node.js) depuis GitLab sur tout système Linux Debian/Ubuntu ou RedHat/Rocky Linux.

## Description

Ce rôle automatise le déploiement complet de l'application quiz-ansible :
- Installe Node.js via NodeSource
- Clone le dépôt GitLab
- Installe les dépendances npm et compile l'application
- Lance l'application via `serve` en tant que service systemd

## Compatibilité

| OS | Versions |
|----|----------|
| Ubuntu | 20.04, 22.04, 24.04 |
| Debian | 11, 12 |
| Rocky Linux | 8, 9 |
| RHEL / CentOS | 8, 9 |

## Prérequis

- Ansible >= 2.9
- Accès root (become: true)
- Connexion internet sur les hôtes cibles

## Variables

| Variable | Valeur par défaut | Description |
|----------|-------------------|-------------|
| `quiz_repo_url` | `https://gitlab.com/ftutorials-labs/quiz-ansible.git` | URL du dépôt GitLab |
| `quiz_app_dir` | `/opt/quiz-ansible` | Répertoire d'installation |
| `nodejs_version` | `23` | Version majeure de Node.js |
| `quiz_port` | `3000` | Port d'écoute de l'application |
| `quiz_user` | `root` | Utilisateur système |

## Utilisation

### Installation du rôle

```bash
ansible-galaxy install arosfa.quiznode
```

### Exemple de playbook

```yaml
---
- name: Déploiement de quiz-ansible
  hosts: all
  become: true
  roles:
    - arosfa.quiznode
```

### Surcharge des variables

```yaml
---
- name: Déploiement de quiz-ansible
  hosts: all
  become: true
  vars:
    quiz_port: 8080
    quiz_app_dir: "/srv/quiz"
  roles:
    - arosfa.quiznode
```

## License

MIT

## Auteur

arosfa
