# Vagrant — P_Bulle

**Vagrant** est un outil open-source (créé par HashiCorp) qui permet d'automatiser la création, la configuration et la gestion de machines virtuelles à partir de fichiers de code (**Infrastructure as Code**).

Ce n'est **pas un hyperviseur** : il ne remplace pas VirtualBox, VMware ou KVM.

Concrètement, ça sert à :
- **Supprimer l'installation manuelle :** plus besoin de télécharger d'ISO ni de cliquer sur « Suivant » dans un assistant d'installation.
- **Garantir la reproductibilité :** un simple fichier texte (`Vagrantfile`) suffit pour déployer exactement la même VM (OS, RAM, IP, utilisateurs, paquets) sur n'importe quel PC.
- **Rendre les VM jetables :** si tu casses ta configuration système ou réseau, un `vagrant destroy -f && vagrant up` te remet une machine neuve en quelques minutes.
- **Partager facilement un environnement :** tu versionnes juste ton `Vagrantfile` sur Git (quelques Ko) au lieu de transférer une image disque de plusieurs Go.

---

## Concepts clés : Box vs Vagrantfile

- **La Box** : c'est l'image de base (un modèle de disque dur avec l'OS déjà installé et prêt à l'emploi) que Vagrant clone à chaque nouvelle VM.
- **Le Vagrantfile** : c'est le fichier de configuration (la « recette ») qui indique à Vagrant quelle box utiliser et comment la personnaliser (RAM, CPU, IP fixe, utilisateurs, paquets à installer, dossiers partagés).

### Syntaxe du `Vagrantfile`

Le fichier utilise la syntaxe Ruby basée sur des blocs **`do ... end`** :

```ruby
Vagrant.configure("2") do |config|
  # Le "2" correspond à la version 2 de la configuration Vagrant
  ...
end
```

---

## Tableau récapitulatif des releases

| Version | Labo | Provider | VMs / Boxes | Release |
| :--- | :--- | :--- | :--- | :--- |
| `v1.0` | Ubuntu 24.04 Desktop (XFCE + xrdp) | VirtualBox | `ubuntu-agashae.box` (1 VM) | [Release v1.0](https://github.com/Agashae/Vagrant/releases/tag/v1.0) |
| `v1.1-samba` | Serveur de fichiers Samba multi-VM | VMware (`vmware_desktop`) | `nas-agashae.box`, `client-agashae.box` (2 VMs) | [Release v1.1-samba](https://github.com/Agashae/Vagrant/releases/tag/v1.1-samba) |
| `v1.2-fedora-rdp` | Fedora 41 + XFCE / xrdp | VMware (`vmware_desktop`) | `fedora-agashae.box` / `bento/fedora-41` (1 VM) | [Release v1.2-fedora-rdp](https://github.com/Agashae/Vagrant/releases/tag/v1.2-fedora-rdp) |

---

## Architecture des labos

### `v1.0` — Ubuntu 24.04 Desktop

- **Provider :** VirtualBox (`vb.gui = false`, mode *headless*)
- **Box :** `ubuntu-agashae.box` (basée sur `bento/ubuntu-24.04`, commit `252d571`)
- **Hostname / VirtualBox :** `MonVagrantCustomAgashaePremakumar`
- **Ressources :** 4 Go de RAM (`4096` Mo), 4 CPUs
- **Réseau :** IP fixe privée `192.168.56.10`
- **Dossier partagé :** `./partage` (hôte Windows) ↔ `/home/vagrant/partage` (VM)
- **Provisioning & outils :**
  - `cloud-init` (`user-data.yml` : hostname, utilisateurs, timezone, locale, `runcmd`, `/var/log/cloud-init-demo.txt`)
  - Outils CLI : `7zip`, `curl`, `btop`, `ncdu`
  - Bureau léger **XFCE** (`xfce4`, `xfce4-goodies`) + serveur **xrdp** (port `3389`)
  - Authentification SSH par mot de passe activée (`PasswordAuthentication yes`)
- **Identifiants :**
  - `agashae` / `premakumar` : utilisateur standard (sans `sudo`) — SSH & RDP
  - `vagrant` / `vagrant` : administrateur (`sudo` sans mot de passe) — `vagrant ssh` & RDP

### `v1.1-samba` — Serveur de fichiers Samba (multi-VM)

Une `.box` Vagrant ne pouvant contenir qu'une seule machine virtuelle, ce labo repose sur deux boxes distinctes déployées sur le même réseau privé (source : [v1.1-samba/Vagrantfile](v1.1-samba/Vagrantfile)) :

| VM | Box | IP privée | Rôle |
| :--- | :--- | :--- | :--- |
| `nas` | `nas-agashae.box` | `192.168.58.12` | Serveur de fichiers Samba |
| `client` | `client-agashae.box` | `192.168.58.13` | Client SMB (`cifs-utils`) |

- **Provider :** VMware (`vmware_desktop`)
- **Provisioning `nas` (`192.168.58.12`) :**
  - Utilisateur système `agashae` sans shell (`/usr/sbin/nologin`) + compte Samba associé (`smbpasswd`)
  - Dossier partagé `/srv/samba/partage` (`0770`, propriétaire `agashae:agashae`)
  - Configuration `/etc/samba/smb.conf` : `guest ok = no`, `valid users = agashae`, masques `0660` (fichiers) / `0770` (dossiers)
- **Provisioning `client` (`192.168.58.13`) :**
  - Installation de `cifs-utils`
  - Montage automatique de `//192.168.58.12/partage` sur `/mnt/nas`
  - Création du fichier de test `/mnt/nas/test.txt` contenant `Test Samba OK`

### `v1.2-fedora-rdp` — Fedora 41 + XFCE / xrdp

- **Provider :** VMware (`vmware_desktop`, `vm.gui = true`)
- **Box :** `bento/fedora-41` (ou `fedora-agashae.box`, source : [v1.2-fedora-rdp/Vagrantfile](v1.2-fedora-rdp/Vagrantfile))
- **Hostname / VMware :** `fedora-agashae`
- **Ressources :** 2 Go de RAM (`2048` Mo), 2 vCPUs
- **Réseau :** `forwarded_port` (`guest: 3389`, `host: 3389`, `auto_correct: true`) au lieu de `private_network` pour éviter l'erreur `NetworkManager IP configuration could not be reserved`
- **Provisioning :**
  - Installation de `xfce-desktop-environment` et `xrdp` (`xrdp-selinux` inclus, SELinux reste `Enforcing`)
  - Activation de `xrdp` et ouverture du service `rdp` dans `firewalld`
  - Configuration de `/home/vagrant/.xsession` (`startxfce4`)
- **Identifiant :** `vagrant` / `vagrant`

---

## Comment l'utiliser

### Prérequis
- **VirtualBox** (pour `v1.0`) ou **VMware** (pour `v1.1-samba`, `v1.2-fedora-rdp`) installé
- **Vagrant** installé

### Déploiement
1. Récupérer les boxes et commandes d'installation depuis la release souhaitée dans le tableau ci-dessus (ou cloner le dépôt).
2. Ouvrir un terminal dans le dossier du projet et lancer :
   ```bash
   vagrant up
   ```
   *(Le premier démarrage initialise la/les VM et exécute le provisioning automatiquement.)*

*(Alternative : pour partir d'une box depuis le catalogue HashiCorp, ex. [ubuntu/trusty64](https://portal.cloud.hashicorp.com/vagrant/discover/ubuntu/trusty64) :)*
```bash
vagrant init ubuntu/trusty64 --box-version 20191107.0.0
vagrant up --provider VirtualBox
```

### Connexion aux VMs
- **En SSH (via Vagrant) :**
  ```bash
  vagrant ssh          # Labo mono-VM (v1.0, v1.2-fedora-rdp)
  vagrant ssh nas      # Labo multi-VM (v1.1-samba)
  vagrant ssh client   # Labo multi-VM (v1.1-samba)
  ```
- **En Bureau à distance (RDP / port 3389, `v1.0` et `v1.2-fedora-rdp`) depuis Windows :**
  1. Faire `Win + R`, taper `mstsc` et valider.
  2. Saisir l'IP de la VM (`192.168.56.10` pour `v1.0`, `127.0.0.1:3389` ou l'IP NAT pour `v1.2-fedora-rdp`).
  3. Se connecter avec le compte `agashae` (pour `v1.0`) ou `vagrant` (pour `v1.0` / `v1.2-fedora-rdp`).

---

## Tests et commandes de vérification

> **Note Windows (CMD / PowerShell) :** les commandes Linux (`sudo`, `cat`, `ls`, `grep`) doivent être exécutées à l'intérieur des VMs via `vagrant ssh <nom> -c "..."` et non directement dans le terminal Windows.

### Gestion de la VM (depuis le PC hôte)

| Commande | Action |
| :--- | :--- |
| `vagrant up` | Crée et démarre la ou les VMs |
| `vagrant ssh [nom]` | Ouvre un terminal SSH dans la VM |
| `vagrant reload [nom]` | Redémarre la VM en appliquant les modifications du `Vagrantfile` |
| `vagrant reload --provision` | Redémarre et ré-exécute le provisioning |
| `vagrant halt` | Éteint proprement la ou les VMs |
| `vagrant destroy -f` | Supprime complètement la ou les VMs |
| `vagrant status` | Affiche l'état actuel de la VM |

### Vérification `v1.0`

```bash
vagrant ssh -c "id agashae && systemctl is-active xrdp"
```

### Vérification `v1.1-samba`

1. **Vérifier côté `nas` le fichier créé par le client :**

   ```bash
   vagrant ssh nas -c "sudo cat /srv/samba/partage/test.txt"
   ```

   Résultat attendu : `Test Samba OK`

2. **Tester l'écriture depuis `client` et la lecture côté `nas` :**

   ```bash
   vagrant ssh client -c "echo 'Rapport OK' | tee /mnt/nas/rapport.txt"
   vagrant ssh nas -c "sudo cat /srv/samba/partage/rapport.txt"
   ```

   Résultat attendu : `Rapport OK`

> **Limitation connue (`v1.1-samba`) :** le montage `/mnt/nas` n'est pas encore persisté dans `/etc/fstab` et disparaît après un `vagrant reload client`.

### Vérification `v1.2-fedora-rdp`

```bash
vagrant port
vagrant ssh -c "systemctl is-active xrdp && getenforce"
```

Résultat attendu : `active` et `Enforcing`.
