# Role: users

Rôle Ansible dédié à la gestion déclarative d'utilisateurs administrateurs supplémentaires sur l'infrastructure TALOS (mêmes privilèges que `sentinel`), compatible avec le déploiement continu GitOps (`--connection=local`).

## Fonctionnalités

- Création d'autant de comptes administrateurs que souhaité via la liste `users_admins`.
- Authentification par **clé(s) publique(s) SSH** (`exclusive: true` par défaut, support multi-clés par utilisateur) et mot de passe verrouillé (`!`) par défaut.
- Attribution des mêmes privilèges que `sentinel` : groupes `docker` et `sudo`, shell `/bin/bash`, et élévation `NOPASSWD: ALL` validée par `visudo`.
- Mise à jour automatique d'OpenSSH (`AllowUsers`) via le drop-in `/etc/ssh/sshd_config.d/99z-talos-users.conf` avec validation `sshd -t` avant redémarrage du démon SSH.
- Révocation propre (`state: absent`) : retrait de `AllowUsers`, suppression de la règle `sudoers.d`, du compte et de son groupe primaire.
- Protection stricte des comptes réservés (`root`, `sentinel`, `github-runner`, etc.) et validation du nom d'utilisateur POSIX.

## Variables du Rôle

| Variable | Défaut | Description |
|---|---|---|
| `users_admins` | `[]` | Liste des administrateurs supplémentaires à créer ou révoquer |
| `users_default_shell` | `"/bin/bash"` | Shell par défaut des administrateurs |
| `users_default_groups` | `["docker", "sudo"]` | Groupes supplémentaires attribués par défaut |
| `users_default_sudo_nopasswd` | `true` | Active `NOPASSWD: ALL` dans `/etc/sudoers.d/<user>` |
| `users_sshd_dropin_path` | `"/etc/ssh/sshd_config.d/99z-talos-users.conf"` | Fichier drop-in OpenSSH pour étendre `AllowUsers` |

## Exemple de déclaration (`group_vars`)

```yaml
users_admins:
  - name: "alice"
    state: present
    ssh_pubkeys:
      - "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAI... alice@workstation"
      - "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAI... alice@laptop"

  - name: "ancien-admin"
    state: absent
    remove_home: true
```
