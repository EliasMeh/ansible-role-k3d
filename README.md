ansible-role-k3d
================

Déploie automatiquement un cluster Kubernetes léger avec k3d et expose une application NGINX via NodePort.

Le rôle installe les prérequis (Docker, k3d, kubectl), crée le cluster, puis déploie NGINX avec une page HTML personnalisée servie via un ConfigMap Kubernetes.

Requirements
------------

- Ansible 2.9+
- Accès `become` (sudo) sur la machine cible
- Machine cible : Ubuntu/Debian
- Docker doit être accessible (ou sera installé automatiquement)

Role Variables
--------------

Variables définies dans `defaults/main.yaml` (surchargeables) :

| Variable           | Valeur par défaut | Description                        |
|--------------------|-------------------|------------------------------------|
| `k3d_cluster_name` | `k3d-lab`         | Nom du cluster k3d                 |
| `k3d_nodeport`     | `30080`           | Port NodePort exposé sur l'hôte    |

Structure des tâches
--------------------

| Fichier          | Description                                      |
|------------------|--------------------------------------------------|
| `install.yaml`    | Installe Docker, k3d et kubectl si absents       |
| `cluster.yaml`    | Crée le cluster et récupère le kubeconfig        |
| `deploy.yaml`     | Génère le manifest K8s, applique et vérifie      |

Personnaliser la page HTML
--------------------------

Modifier le fichier `files/index.html` du rôle pour changer la page affichée par NGINX.

Dependencies
------------

Aucune dépendance externe.

Example Playbook
----------------

```yaml
- hosts: localhost
  connection: local
  become: true
  roles:
    - role: EliasMeh.k3d

# Surcharger les variables :
- hosts: localhost
  connection: local
  become: true
  roles:
    - role: EliasMeh.k3d
      vars:
        k3d_cluster_name: mon-cluster
        k3d_nodeport: 31000
```

Accès après déploiement
-----------------------

```
http://localhost:30080
```

License
-------

MIT

Author Information
------------------

EliasMeh — [github.com/EliasMeh](https://github.com/EliasMeh)
