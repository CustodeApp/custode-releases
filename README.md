<div align="center">

# Custode

### Votre médiathèque personnelle.

Un serveur multimédia auto-hébergé pour organiser et regarder vos films, séries et vidéos sur tous vos écrans, chez vous comme à distance.

<br>

![Version](https://img.shields.io/badge/serveur-1.2.8-16BFB5?style=flat-square)
![Self Hosted](https://img.shields.io/badge/self--hosted-oui-16BFB5?style=flat-square)
![Platform](https://img.shields.io/badge/apps-Windows%20%7C%20Android%20%7C%20Android%20TV%20%7C%20Web-16BFB5?style=flat-square)

<br>

**Votre collection. Votre serveur. Votre liberté.**

</div>

---

## Présentation

Custode transforme un NAS, un PC Windows ou un serveur Linux en médiathèque personnelle. Il analyse vos dossiers, reconnaît les films et les séries, récupère affiches, résumés et distribution, puis diffuse vos fichiers dans leur qualité d'origine vers le navigateur, l'application Windows, le téléphone Android ou la télévision Android TV.

Vos fichiers restent chez vous : pas de compte en ligne obligatoire, pas de cloud.

## Fonctionnalités

### Médiathèque
- **Reconnaissance automatique** des films, séries, saisons et épisodes, avec affiches, fonds, résumés, genres et distribution.
- **Plusieurs médiathèques** : films, séries, dessins animés, documentaires, concerts et spectacles, fichiers personnels.
- **Navigation rapide** : tri, filtres par genre, décennie et « non vus », barre alphabétique, taille des vignettes réglable.
- **Page de chaque épisode** et **bandes-annonces** des films et séries (ouvertes dans YouTube).
- **Miniatures anti-spoil** (facultatif, par profil) : l'image des épisodes pas encore regardés est floutée.
- **Pages acteurs** avec leur filmographie présente sur votre serveur.
- **Correction de l'identification** quand un titre a été mal reconnu.
- **Badges de qualité** (résolution, HDR, audio) et sous-titres intégrés ou externes.
- **Sélecteur de dossiers** intégré pour ajouter une médiathèque sans taper de chemin.

### Lecture
- **Lecture directe** : les fichiers sont envoyés tels quels, sans réencodage ni perte de qualité.
- **Conversion facultative** avec ffmpeg pour les appareils qui ne lisent pas un format.
- **Choix de la qualité** (Originale, 1080p, 720p, 480p) : demande ffmpeg et le réglage « Réencoder la vidéo si nécessaire » sur le serveur.
- **Passer l'intro et le générique** : d'un bouton, ou automatiquement. Le serveur les repère tout seul avec la formule VIP ; les chapitres de vos fichiers suffisent sinon.
- **Son normalisé** (facultatif) : volume rapproché entre dialogues et scènes bruyantes.
- **Reprise de lecture** et rangée « Continuer à regarder ».
- **Épisode suivant** automatique, lecture aléatoire ou en boucle.
- **Liste « À voir »** et historique de visionnage.

### Comptes et profils
- **Plusieurs utilisateurs**, chacun avec sa progression, son accueil personnalisé et sa photo de profil.
- **Contrôle parental** (VIP) : limite d'âge par compte, à partir des classifications des films et séries.
- **Gestion des droits** : administrateur, utilisateurs, téléchargements autorisés ou non.

### Accès à distance
- **Accès depuis l'extérieur** sans configuration compliquée : détection de l'adresse publique, saisie manuelle possible, bouton « Copier les informations » pour les partager.
- **Connexion sécurisée** avec certificat épinglé.
- **Découverte automatique** des serveurs sur le réseau local.

### Applications
- **Navigateur web** : interface complète, en français et en anglais.
- **Windows** : application native, lit tous les formats courants (MKV, HEVC…).
- **Android** : application téléphone avec la même interface.
- **Android TV** : application pensée pour la télécommande, avec menus par appui long et écran d'accueil personnalisé.

### Administration
- **Tableau de bord**, et page **Activité** (VIP) : lectures en cours, débit, processeur, historique et statistiques.
- **Sauvegarde et restauration** (VIP) depuis le navigateur.
- **Sauvegardes automatiques** de la base, chaque nuit et avant chaque migration.
- **Mises à jour automatiques et signées** : le serveur et les applications proposent la nouvelle version, l'utilisateur accepte ou refuse. Chaque fichier est vérifié par signature numérique avant installation.

### Formules
- **Gratuite** : toutes les fonctions essentielles de la médiathèque.
- **VIP** : comptes supplémentaires, accès à distance, contrôle parental, repérage des intros et génériques, Activité, sauvegarde et restauration, icônes des médiathèques, téléchargement de vidéos pour les regarder hors ligne.

## Plateformes

| Composant | Plateformes |
|:---|:---|
| Serveur | NAS (Linux ARM64, testé sur TerraMaster ; Synology DSM 7), Linux x86-64, Windows, Docker |
| Applications | Navigateur web, Windows, Android, Android TV |

## Téléchargement

Toutes les versions sont disponibles dans la section **[Releases](https://github.com/CustodeApp/custode-releases/releases/latest)** :

| Fichier | Pour |
|:---|:---|
| `Custode-Setup-x.y.z.exe` | Application Windows |
| `custode-x.y.z.apk` | Application Android (téléphone) |
| `custode-tv-x.y.z.apk` | Application Android TV |
| `custode-server-linux-arm64` | Serveur pour NAS ARM64 |
| `custode-linux-amd64.tar.gz` | Serveur Linux standard (avec service systemd) |
| `custode-x.y.z-synology-x86_64.spk` / `custode-x.y.z-synology-armv8.spk` | Serveur pour NAS Synology (DSM 7), Intel/AMD / ARM 64 bits |
| `custode-server-windows-amd64.exe` | Serveur Windows |

Une fois installés, le serveur et les applications vous préviennent eux-mêmes des nouvelles versions.

## Installation

L'installation se fait en deux temps : **le serveur** (sur la machine qui contient vos vidéos), puis **les applications** (sur les écrans où vous regardez).

<details open>
<summary><b>En bref</b></summary>

1. Installez le serveur sur votre NAS, votre PC Windows ou votre serveur Linux.
2. Ouvrez son adresse dans un navigateur, créez le compte administrateur et ajoutez vos dossiers de films et de séries.
3. Installez l'application sur vos écrans : le serveur apparaît tout seul sur le réseau de la maison.

</details>

### 1. Installer le serveur

Choisissez la machine qui contient vos vidéos et qui reste allumée.

| Votre machine | Fichier à télécharger |
|:---|:---|
| PC Windows | `custode-server-windows-amd64.exe` |
| PC ou serveur Linux (Intel/AMD) | `custode-linux-amd64.tar.gz` |
| NAS ARM 64 bits (TerraMaster, etc.) | `custode-server-linux-arm64` |
| NAS Synology (DSM 7), Intel/AMD | `custode-x.y.z-synology-x86_64.spk` |
| NAS Synology (DSM 7), ARM 64 bits | `custode-x.y.z-synology-armv8.spk` |

<details>
<summary><b>Windows</b></summary>

1. Créez un dossier, par exemple `C:\Custode`, et placez-y `custode-server-windows-amd64.exe`.
2. Double-cliquez sur le fichier. Si Windows affiche « Windows a protégé votre ordinateur », cliquez sur **Informations complémentaires** puis **Exécuter quand même**.
3. Si le pare-feu le demande, autorisez l'accès sur les **réseaux privés**.
4. Ouvrez **http://localhost:8096** dans votre navigateur.

La fenêtre du serveur doit rester ouverte. Pour qu'il démarre avec Windows : touches `Windows + R`, tapez `shell:startup`, puis placez dans ce dossier un raccourci vers le fichier `.exe`.

Le port 8096 est déjà pris (Emby ou Jellyfin installé) ? Créez à côté du `.exe` un fichier `custode.json` contenant `{"port": 18096}`, relancez, puis ouvrez http://localhost:18096.

</details>

<details>
<summary><b>Linux (PC ou serveur Intel/AMD)</b></summary>

```sh
tar xzf custode-linux-amd64.tar.gz
cd custode-linux-amd64
sudo mkdir -p /opt/custode
sudo cp custode-server-linux-amd64 custode.json /opt/custode/
sudo chmod +x /opt/custode/custode-server-linux-amd64

# Démarrage automatique
sudo useradd --system --no-create-home custode
sudo chown -R custode:custode /opt/custode
sudo cp custode.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now custode
```

Ouvrez ensuite **http://adresse-de-la-machine:18096**.

- L'utilisateur `custode` doit pouvoir lire vos dossiers de vidéos. Un dossier dans `/home/vous` est souvent fermé aux autres comptes : utilisez le vrai chemin du disque (par exemple `/mnt/medias/films`).
- Pare-feu actif ? Ouvrez `18096/tcp` (accès local), `18443/tcp` (accès à distance) et `18097/udp` (découverte par les applications).
- Le fichier `LISEZMOI.txt` de l'archive détaille chaque étape.

</details>

<details>
<summary><b>NAS ARM 64 bits</b></summary>

1. Activez l'accès SSH dans les réglages de votre NAS.
2. Copiez `custode-server-linux-arm64` dans un dossier du NAS, par exemple `Custode` dans votre dossier personnel.
3. Connectez-vous en SSH, allez dans ce dossier, puis :
   ```sh
   chmod +x custode-server-linux-arm64
   echo '{"port": 18096}' > custode.json
   ./custode-server-linux-arm64 -config custode.json >> custode.log 2>&1 < /dev/null &
   ```
4. Ouvrez **http://adresse-du-nas:18096**.

Les données du serveur (base, images) sont rangées dans le dossier `data` à côté du fichier. Pour un démarrage automatique, ajoutez la commande de l'étape 3 aux tâches au démarrage de votre NAS.

</details>

<details>
<summary><b>Synology (DSM 7)</b></summary>

1. Choisissez le bon fichier selon le processeur de votre modèle : `custode-x.y.z-synology-x86_64.spk` pour un processeur Intel/AMD, `custode-x.y.z-synology-armv8.spk` pour un processeur ARM 64 bits. Pour le savoir, consultez sur le site de Synology la page « Quel type de processeur mon Synology NAS possède-t-il ? ». Les modèles ARM 32 bits ne sont pas pris en charge.
2. Ouvrez le **Centre de paquets**, cliquez sur **Installation manuelle**, choisissez le fichier `.spk` et suivez l'assistant.
3. Donnez au paquet l'accès à vos vidéos : il tourne sous son propre compte système `custode`. Dans **Panneau de configuration > Dossier partagé**, sélectionnez votre dossier de vidéos, **Modifier > Autorisations**, choisissez dans le menu déroulant **Utilisateurs système interne**, puis réglez `custode` sur **Lecture seule**. Répétez pour chaque dossier de vidéos.
4. Ouvrez Custode avec le bouton **Ouvrir** du Centre de paquets, ou à l'adresse **http://adresse-du-nas:18096**.

Le serveur propose la nouvelle version et s'installe tout seul une fois que vous l'acceptez. Installer un `.spk` plus récent par-dessus fonctionne aussi. Désinstaller le paquet supprime la base de données et les images de Custode, mais jamais vos vidéos. Désinstaller le paquet supprime aussi les sauvegardes nocturnes (même dossier de données) et donne un nouvel identifiant au serveur : après une réinstallation, redemandez votre licence VIP pour la lier de nouveau.

</details>

### 2. Premier lancement

À la première ouverture, un assistant en 5 étapes vous guide (vous pouvez le passer, il reprend là où vous l'avez laissé) :

1. **Bienvenue**.
2. Créez le **compte administrateur** (nom et mot de passe).
3. **Vos vidéos** : ajoutez une médiathèque, son type (films, séries…) et son dossier, choisi avec le sélecteur intégré.
4. **Clé TMDB** (facultative, voir ci-dessous).
5. **C'est prêt**.

Ensuite, Custode analyse les fichiers et récupère affiches, résumés et distribution. Comptez quelques minutes pour une grande collection. Dans **Utilisateurs**, créez un compte pour chaque membre de la famille.

<details>
<summary><b>Recommandé : votre clé TMDB gratuite (affiches, résumés et logos plus complets)</b></summary>

Sans clé, Custode trouve déjà les fiches de vos films et séries grâce à Wikidata, Wikipédia et TVMaze. Avec une clé **TMDB** (The Movie Database), il s'y ajoute :

- des affiches, des fonds et des résumés en français plus complets ;
- les **logos des titres** (affichés à la place du nom sur Android TV et dans le lecteur) ;
- les sagas et la classification par âge plus précises.

La clé gratuite de TMDB est réservée à un **usage personnel et non commercial** : Custode n'en fournit donc pas, chaque propriétaire de serveur utilise **sa propre clé**. Elle reste sur votre serveur et n'est jamais partagée.

**Obtenir votre clé (5 minutes, gratuit)**

1. Créez un compte sur **[themoviedb.org](https://www.themoviedb.org/signup)** et validez votre adresse e-mail.
2. Ouvrez **[Paramètres → API](https://www.themoviedb.org/settings/api)** et demandez une clé « **Developer** ».
3. Remplissez le petit formulaire : type d'usage **personnel**, nom de l'application **Custode**, et une courte description (par exemple « serveur multimédia personnel pour ma famille »).
4. Une fois la demande acceptée (en général immédiatement), copiez le **jeton d'accès en lecture à l'API** (« API Read Access Token »). La « Clé d'API » plus courte fonctionne aussi.

**L'enregistrer dans Custode**

1. Sur le site de votre serveur, ouvrez **Sources des fiches**.
2. Dans **Clé TMDB (facultative)**, collez la clé puis cliquez sur **Enregistrer la clé**.
3. Depuis le **Tableau de bord**, lancez une analyse de vos médiathèques : les fiches sont complétées et les logos arrivent en arrière-plan.

*Ce produit utilise l'API de TMDB mais n'est ni approuvé ni certifié par TMDB.*

</details>

### 3. Installer les applications

| Écran | Fichier | Installation |
|:---|:---|:---|
| PC Windows | `Custode-Setup-x.y.z.exe` | Double-clic, puis suivez l'assistant. Si Windows affiche un avertissement : **Informations complémentaires**, puis **Exécuter quand même**. |
| Téléphone Android | `custode-x.y.z.apk` | Ouvrez le fichier sur le téléphone et autorisez l'installation d'applications inconnues quand Android le demande. |
| Android TV | `custode-tv-x.y.z.apk` | Avec l'application gratuite **Downloader** sur la TV, ouvrez le lien du fichier `custode-tv` de la dernière version, puis installez-le. |
| Navigateur | rien à installer | Ouvrez l'adresse du serveur. |

Sur le réseau de la maison, l'application trouve le serveur toute seule (**Serveurs trouvés**). Sinon, saisissez son adresse, par exemple `http://192.168.1.10:18096`.

### 4. Regarder depuis l'extérieur (VIP)

Dans l'interface web, page **Accès à distance** :

- si votre box accepte l'UPnP, le port s'ouvre tout seul ;
- sinon, ouvrez-le sur la box : port **18443** (TCP) vers l'adresse locale du serveur ;
- **Copier les informations** donne l'adresse et l'empreinte de sécurité à envoyer à vos proches.

L'administration du serveur reste accessible uniquement depuis le réseau de la maison.

### Besoin d'aide ?

- **Le serveur n'apparaît pas dans l'application** : vérifiez que les deux sont sur le même réseau et que le port `18097/udp` n'est pas bloqué, ou saisissez l'adresse à la main.
- **Un film est mal reconnu** : ouvrez sa fiche, puis **Corriger l'identification**.
- **Mot de passe administrateur oublié** : sur la page de connexion du site, depuis le réseau de la maison, choisissez **Mot de passe oublié ?**.
- **Les qualités réduites sont grisées** : le lecteur indique pourquoi. Il faut ffmpeg sur le serveur, puis activer **Réencoder la vidéo si nécessaire** dans **Administration > Lecture et conversion**. Déconseillé sur un NAS peu puissant.

## Feuille de route

- [x] Lecture directe en qualité originale
- [x] Applications Windows, Android et Android TV
- [x] Accès à distance et partage des informations du serveur
- [x] Profils, accueil personnalisé et contrôle parental
- [x] Interface web en français et en anglais
- [x] Mises à jour automatiques signées
- [x] Guide d'installation
- [x] Paquet Synology
- [x] Passage de l'intro et du générique
- [ ] Captures d'écran
- [ ] Nouvelles langues
- [ ] Publication sur le Play Store

## Licence

Custode est un logiciel propriétaire. Les fichiers publiés ici sont destinés à l'installation et à la mise à jour de l'application.

---

<div align="center">

**Custode** · Votre collection. Votre serveur. Votre liberté.

</div>
