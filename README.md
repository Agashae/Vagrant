# Vagrant (P_BULLE)

**Vagrant** est un outil open-source (créé par HashiCorp) qui permet d'automatiser la création, la configuration et la gestion de machines virtuelles à partir de fichiers de code (**Infrastructure as Code**).

Ce n'est **pas un hyperviseur** : il ne remplace pas VirtualBox, VMware ou KVM.

Concrètement, ça sert à :
- **Supprimer l'installation manuelle :** plus besoin de télécharger d'ISO ni de cliquer sur « Suivant » dans un assistant d'installation.
- **Garantir la reproductibilité :** un simple fichier texte (`Vagrantfile`) suffit pour déployer exactement la même VM (OS, RAM, IP, utilisateurs, paquets) sur n'importe quel PC.
- **Rendre les VM jetables :** si tu casses ta configuration système ou réseau, un `vagrant destroy && vagrant up` te remet une machine neuve en quelques minutes.
- **Partager facilement un environnement :** tu versionnes juste ton `Vagrantfile` sur Git (quelques Ko) au lieu de transférer une image disque de plusieurs Go.

Ce dépôt documente la prise en main de **Vagrant** avec **VirtualBox** : création d'une machine virtuelle reproductible, provisioning automatique, dossier partagé et accès distant (SSH / RDP).

---

## Vagrant vs Docker

Bien que les deux outils servent à automatiser et reproduire des environnements, ils ne travaillent pas au même niveau :

| Critère | Vagrant | Docker |
| :--- | :--- | :--- |
| **Technologie** | Machines virtuelles complètes (via VirtualBox, VMware, etc.) | Conteneurs (partagent le noyau / kernel de l'OS hôte) |
| **Isolation** | Totale (OS complet, noyau dédié, matériel virtualisé) | Au niveau des processus (plus légère) |
| **Ressources (RAM / Disque)** | Lourdes (plusieurs Go de RAM et de disque par VM) | Très légères (quelques Mo) |
| **Temps de démarrage** | Quelques dizaines de secondes à 1 minute | Quasi instantané (quelques secondes) |
| **Fichier de config** | `Vagrantfile` (base : une **Box**) | `Dockerfile` / `compose.yml` (base : une **Image**) |
| **Cas d'usage idéal** | Simuler une vraie machine (réseau, système, OS différent, lab infra) | Isoler et déployer une application ou un service (web, BDD, API) |

En résumé : **Docker** isole une *application*, tandis que **Vagrant** virtualise une *machine complète*.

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

## Contenu de mon `Vagrantfile`

Ce `Vagrantfile` déploie automatiquement une VM Ubuntu prête à l'emploi avec les caractéristiques suivantes :

- **Système de base :** Box `bento/ubuntu-24.04`
- **Nom de la VM (hostname & VirtualBox) :** `MonVagrantCustomAgashaePremakumar`
- **Ressources :** 4 Go de RAM (`4096` Mo), 4 CPUs, mode *headless* (`vb.gui = false`)
- **Réseau :** IP fixe privée `192.168.56.10` (accessible directement depuis le PC hôte)
- **Dossier partagé :** `./partage` (hôte Windows) synchronisé avec `/home/vagrant/partage` (VM)
- **Outils CLI installés :** `7zip`, `curl`, `btop` (monitoring CPU/RAM), `ncdu` (espace disque)
- **Interface graphique & RDP :** bureau léger **XFCE** (`xfce4`, `xfce4-goodies`) + serveur **xrdp** configuré pour les utilisateurs `agashae` et `vagrant`
- **Sécurité & accès :** authentification par mot de passe activée en SSH (`PasswordAuthentication yes`) et utilisateur `agashae` créé sans droits `sudo`

---

## Comment l'utiliser

### Prérequis
- **VirtualBox** installé
- **Vagrant** installé

### Déploiement
1. Cloner le dépôt (ou copier le `Vagrantfile` dans un dossier local).
2. Ouvrir un terminal dans ce dossier et lancer :
   ```bash
   vagrant up
   ```
   *(Le premier démarrage télécharge la box et exécute tout le script de provisioning automatiquement.)*

*(Alternative : pour partir d'une box depuis le catalogue HashiCorp, ex. [ubuntu/trusty64](https://portal.cloud.hashicorp.com/vagrant/discover/ubuntu/trusty64) :)*
```bash
vagrant init ubuntu/trusty64 --box-version 20191107.0.0
vagrant up --provider VirtualBox
```

### Connexion à la VM
- **En SSH (via Vagrant, compte `vagrant`) :**
  ```bash
  vagrant ssh
  ```
- **En SSH (directement par IP, compte `agashae`) :**
  ```bash
  ssh agashae@192.168.56.10
  ```
- **En Bureau à distance (RDP / port 3389) depuis Windows :**
  1. Faire `Win + R`, taper `mstsc` et valider.
  2. Saisir l'IP **`192.168.56.10`**.
  3. Se connecter avec l'un des comptes ci-dessous.

---

## Identifiants (Logins)

| Utilisateur | Mot de passe | Rôle / Droits | Accès |
| :--- | :--- | :--- | :--- |
| **`agashae`** | `premakumar` | Utilisateur standard (sans `sudo`) | SSH & RDP (XFCE) |
| **`vagrant`** | `vagrant` | Administrateur (`sudo` sans mot de passe) | SSH (`vagrant ssh`) & RDP (XFCE) |

---

## Commandes utiles

### Gestion de la VM (depuis le PC hôte)

| Commande | Action |
| :--- | :--- |
| `vagrant up` | Crée et démarre la VM (télécharge la box si nécessaire) |
| `vagrant ssh` | Ouvre un terminal SSH dans la VM avec le compte `vagrant` |
| `vagrant reload` | Redémarre la VM en appliquant les modifications du `Vagrantfile` (RAM, IP, dossier partagé) |
| `vagrant reload --provision` | Redémarre la VM et ré-exécute le script de provisioning |
| `vagrant halt` | Éteint proprement la VM |
| `vagrant destroy -f` | Supprime complètement la VM pour repartir de zéro |
| `vagrant status` | Affiche l'état actuel de la VM |

### Vérifications dans la VM (en SSH)

```bash
# Vérifier les outils installés
which 7z curl btop ncdu

# Vérifier l'utilisateur agashae et ses groupes (absence de sudo)
id agashae

# Vérifier le dossier partagé
ls -la /home/vagrant/partage

# Vérifier que le serveur RDP écoute bien sur le port 3389
systemctl is-active xrdp && ss -tlnp | grep 3389
```
