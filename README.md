# Vagrant — Labos d'apprentissage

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

---

## Architecture des labos

### `v1.0` — Ubuntu 24.04 Desktop

- **Provider :** VirtualBox
- **Box :** `ubuntu-agashae.box` (commit `252d571`)
- **Rôle :** Poste de travail Ubuntu 24.04 avec accès graphique distant.
- **Provisioning :**
  - Initialisation via `cloud-init`
  - Création de l'utilisateur `agashae`
  - Installation du bureau **XFCE** et du serveur **xrdp**

---

## Comment l'utiliser

### Prérequis
- **VirtualBox** installé
- **Vagrant** installé

### Déploiement
1. Récupérer la box et les instructions d'installation depuis la [Release v1.0](https://github.com/Agashae/Vagrant/releases/tag/v1.0) (ou cloner le dépôt dans un dossier local).
2. Ouvrir un terminal dans ce dossier et lancer :
   ```bash
   vagrant up
   ```
   *(Le premier démarrage initialise la VM et exécute le provisioning automatiquement.)*

*(Alternative : pour partir d'une box depuis le catalogue HashiCorp, ex. [ubuntu/trusty64](https://portal.cloud.hashicorp.com/vagrant/discover/ubuntu/trusty64) :)*
```bash
vagrant init ubuntu/trusty64 --box-version 20191107.0.0
vagrant up --provider VirtualBox
```

### Connexion à la VM
- **En SSH (via Vagrant) :**
  ```bash
  vagrant ssh
  ```
- **En Bureau à distance (RDP / port 3389) depuis Windows :**
  1. Faire `Win + R`, taper `mstsc` et valider.
  2. Saisir l'IP de la VM.
  3. Se connecter avec le compte `agashae` (ou `vagrant`).

---

## Tests et commandes de vérification

> **Note Windows (CMD / PowerShell) :** les commandes Linux (`sudo`, `cat`, `ls`, `grep`) doivent être exécutées à l'intérieur de la VM via `vagrant ssh -c "..."` et non directement dans le terminal Windows.

### Gestion de la VM (depuis le PC hôte)

| Commande | Action |
| :--- | :--- |
| `vagrant up` | Crée et démarre la VM |
| `vagrant ssh` | Ouvre un terminal SSH dans la VM |
| `vagrant reload` | Redémarre la VM en appliquant les modifications du `Vagrantfile` |
| `vagrant reload --provision` | Redémarre la VM et ré-exécute le provisioning |
| `vagrant halt` | Éteint proprement la VM |
| `vagrant destroy -f` | Supprime complètement la VM |
| `vagrant status` | Affiche l'état actuel de la VM |

### Vérification `v1.0`

```bash
vagrant ssh -c "id agashae && systemctl is-active xrdp"
```
