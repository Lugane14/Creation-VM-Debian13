# Créer une machine virtuelle Debian 13 avec VMware Workstation

**Réalisation R2 · BTS SIO option SISR · H3 Hitema**

Dans ce projet, je montre pas à pas comment j’ai créé une machine virtuelle (VM) prête à recevoir **Debian 13**, avec l’assistant de **VMware Workstation Pro** en mode personnalisé. Pour chaque étape, il y a la capture d’écran, le réglage choisi et la raison de ce choix.

📄 **[Lire le guide complet en PDF](Creation_VM_Debian13_Lugane_LUCIATHE.pdf)** (8 pages, 13 captures commentées)

---

## La VM en bref

| Réglage | Valeur |
|---|---|
| Logiciel | VMware Workstation Pro 25H2 (hyperviseur de type 2) |
| Système invité | Debian 13.x, 64 bits (ISO `debian-13.7.0-amd64-DVD`) |
| Processeur | 4 cœurs (2 processeurs × 2 cœurs) |
| Mémoire | 4 Go (4096 Mo) |
| Disque | 100 Go, SCSI, contrôleur LSI Logic, fichier unique alloué au fur et à mesure |
| Réseau | NAT |
| Compatibilité | Workstation 25H2 |

## Avant de commencer

- VMware Workstation est installé sur le PC.
- L’image ISO de Debian 13 est téléchargée depuis le site officiel [debian.org](https://www.debian.org/).
- Le PC hôte a assez de mémoire, de cœurs et d’espace disque à prêter à la VM.

## Les 13 étapes

Cliquez sur une étape pour voir la capture d’écran.

### 1. Démarrer l’assistant

<details>
<summary><b>01 · Choisir le type de configuration</b> → Personnalisée (avancée)</summary>
<br>
<img src="captures/01.png" width="420" alt="Choix du type de configuration">

En mode personnalisé, je choisis moi-même chaque réglage (processeur, mémoire, réseau, disque) au lieu de laisser l’assistant décider.
</details>

<details>
<summary><b>02 · Choisir la compatibilité matérielle</b> → Workstation 25H2</summary>
<br>
<img src="captures/02.png" width="420" alt="Compatibilité matérielle">

C’est la version installée sur mon PC et la plus récente : la VM profite de toutes les fonctions disponibles.
</details>

### 2. Choisir le système

<details>
<summary><b>03 · Indiquer le système à installer</b> → fichier ISO de Debian 13</summary>
<br>
<img src="captures/03.png" width="420" alt="Fichier ISO de Debian">

VMware reconnaît tout seul « Debian 13.x 64 bits ». Au premier démarrage, la VM lance directement l’installation de Debian.
</details>

<details>
<summary><b>04 · Nommer la VM et choisir son dossier</b> → Install Debian 13</summary>
<br>
<img src="captures/04.png" width="420" alt="Nom et emplacement de la VM">

Un nom clair et un dossier dédié : tous les fichiers de la VM (.vmx, .vmdk) sont rangés au même endroit.
</details>

### 3. Donner des ressources

<details>
<summary><b>05 · Régler le processeur</b> → 2 processeurs × 2 cœurs = 4 cœurs</summary>
<br>
<img src="captures/05.png" width="420" alt="Configuration du processeur">

Assez pour que Debian tourne de façon fluide, sans priver le PC hôte. Le total ne doit jamais dépasser le nombre de cœurs du PC.
</details>

<details>
<summary><b>06 · Régler la mémoire vive</b> → 4096 Mo (4 Go)</summary>
<br>
<img src="captures/06.png" width="420" alt="Mémoire de la VM">

Le double de la valeur recommandée (2 Go) pour être à l’aise, en laissant le reste de la mémoire au PC.
</details>

### 4. Brancher le réseau

<details>
<summary><b>07 · Choisir le type de réseau</b> → NAT</summary>
<br>
<img src="captures/07.png" width="420" alt="Type de réseau">

La VM a accès à Internet en passant par l’adresse IP du PC, sans avoir besoin d’une adresse sur le réseau réel.
</details>

### 5. Créer le disque

<details>
<summary><b>08 · Choisir le contrôleur de disque</b> → LSI Logic (recommandé)</summary>
<br>
<img src="captures/08.png" width="420" alt="Contrôleur de disque">

Le choix conseillé par VMware pour Debian, reconnu par Linux sans pilote à ajouter.
</details>

<details>
<summary><b>09 · Choisir le type de disque</b> → SCSI (recommandé)</summary>
<br>
<img src="captures/09.png" width="420" alt="Type de disque">

SCSI va avec le contrôleur LSI Logic choisi juste avant.
</details>

<details>
<summary><b>10 · Créer un nouveau disque virtuel</b> → Créer un disque virtuel</summary>
<br>
<img src="captures/10.png" width="420" alt="Création du disque virtuel">

Le disque virtuel est un simple fichier sur le PC, que la VM voit comme un vrai disque dur.
</details>

<details>
<summary><b>11 · Fixer la taille du disque</b> → 100 Go, fichier unique</summary>
<br>
<img src="captures/11.png" width="420" alt="Taille du disque">

L’espace n’est pas réservé d’avance : le fichier grossit seulement quand la VM écrit des données.
</details>

<details>
<summary><b>12 · Nommer le fichier du disque</b> → Install Debian 13.vmdk</summary>
<br>
<img src="captures/12.png" width="420" alt="Fichier du disque">

`.vmdk` est le format des disques virtuels VMware. Le nom reprend celui de la VM.
</details>

### 6. Vérifier et lancer

<details>
<summary><b>13 · Vérifier le résumé et créer la VM</b> → Terminer</summary>
<br>
<img src="captures/13.png" width="420" alt="Résumé avant création">

Je relis le résumé, je laisse la mise sous tension automatique cochée, puis je clique sur Terminer : la VM démarre sur l’ISO de Debian.
</details>

## À retenir

- VMware Workstation est un **hyperviseur de type 2** : il s’installe comme une application sur Windows.
- Les cœurs, la mémoire et le disque de la VM sont **pris sur le PC hôte** : il faut les doser.
- En **NAT**, la VM a Internet sans être visible sur le réseau réel.

## Compétences du BTS SIO mobilisées

- **5.2** Déployer un service
- **6.1** Mettre en place son environnement d’apprentissage personnel

## La suite

L’installation et la configuration de Debian 13 dans cette VM sont expliquées dans le projet [Installation-Debian13](https://github.com/Lugane14/Installation-Debian13).

---

**Lugane Luciathe**, étudiant en BTS SIO option SISR à H3 Hitema
Portfolio : [lugane.fr](https://lugane.fr) · [LinkedIn](https://www.linkedin.com/in/lugane-luciathe-62610438b/)
