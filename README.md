<div align="center">

<img src="assets/oracle-banner.jpg" alt="Oracle (by Sibylla) — Copilote vocal & tactique pour Star Citizen 5.0" width="100%" />

# ORACLE *(by Sibylla)*

**L'ordinateur de bord vocal & tactique nouvelle génération pour Star Citizen 5.0**  
*« Ce que votre vaisseau du XXXᵉ siècle aurait toujours dû savoir faire — sans sacrifier un seul FPS. »*

<p>
  <a href="https://github.com/Skill2Cochon/Oracle/releases/latest"><img src="https://img.shields.io/badge/Version-v1.0.5-E8AD42?style=for-the-badge" alt="Version v1.0.5" /></a>
  <img src="https://img.shields.io/badge/Windows-10%2F11%20x64-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10/11 x64" />
  <img src="https://img.shields.io/badge/VRAM-0%20Mo-22C55E?style=for-the-badge" alt="0 Mo VRAM" />
  <img src="https://img.shields.io/badge/CPU-~0.4%25-3B82F6?style=for-the-badge" alt="~0,4 % CPU" />
  <img src="https://img.shields.io/badge/CIG_gRPC-20%20Hz%20Officiel-4C9AFF?style=for-the-badge" alt="Télémétrie officielle CIG gRPC 20 Hz" />
  <img src="https://img.shields.io/badge/Defender-0%20Menace-22C55E?style=for-the-badge&logo=microsoftdefender&logoColor=white" alt="Windows Defender 0 menace" />
</p>

<h3>
  <a href="https://github.com/Skill2Cochon/Oracle/releases/latest"><strong>⬇ Télécharger Oracle v1.0.5</strong></a>
  &nbsp;·&nbsp;
  <a href="https://oracle-sibylla.vercel.app/"><strong>🌐 Site officiel</strong></a>
  &nbsp;·&nbsp;
  <a href="#installation-en-3-etapes"><strong>🔑 Guide d'installation</strong></a>
</h3>

</div>

---

## ⚡ Pourquoi Oracle fait passer Star Citizen dans une autre dimension

Star Citizen demande déjà tout à votre CPU et à votre carte graphique. Là où la plupart des « compagnons IA » empilent des modèles locaux de 8 Go de VRAM qui font chuter vos FPS, **Oracle** est forgé en **Rust natif** pour disparaître en arrière-plan et agir comme un véritable ordinateur de bord spatial.

| Critère | **Oracle *(by Sibylla)*** | VoiceAttack | Autres outils d'assistance |
| :--- | :---: | :---: | :---: |
| **VRAM utilisée en jeu** | **0 Mo** | 0 Mo | 4 à 8 Go |
| **Charge CPU au repos** | **~0,4 %** | ~1 à 3 % | 8 à 25 % |
| **Empreinte RAM** | **~55 Mo privés** *(~94 Mo totaux)* | ~100 à 250 Mo *(.NET + plugins)* | 1,5 à 6 Go |
| **Poids de l'installateur** | **10,68 Mo** *(sans droits admin)* | ~15 à 50 Mo *(+ packs voix)* | 500 Mo à 9 Go |
| **Source de données** | **API officielle CIG gRPC 20 Hz** + `Game.log` | Aucune en natif *(voix seule, sans télémétrie)* | OCR écran / capture vidéo |
| **Proactivité & Escouade** | **GPWS, météo sol, survie, Pyro, boucliers & Escouade P2P** | Non *(réactif uniquement, solo)* | Partiel / sans Escouade P2P |
| **Mises à jour** | **Automatiques au lancement** *(0 désinstall)* | Manuelles *(+ profils séparés)* | Manuelles |
| **Conformité CIG & AV** | **Actions gRPC natives · 0 macro auto · 0 menace Defender** | Macros clavier *(sensible aux changements de touches SC)* | Risques de faux positifs |
| **Tarif** | **Gratuit** *(privé Sibylla)* | Payant *(~10 $ + packs voix)* | Payant / abonnement |

---

## 🖥️ Aperçu réel en jeu

| Journal en direct & Commandes vocales | Assistance Tactique Proactive & Vol |
| :---: | :---: |
| <img src="assets/01_accueil.png" alt="Interface principale Oracle — Journal en direct et modes Sally/R2/Multicrew" width="100%" /> | <img src="assets/02_options_proactif.png" alt="Assistance Tactique Proactive — GPWS, Météo sol brut, Checklist pré-vol, Boucliers" width="100%" /> |
| *Contrôle vocal, pastille temps réel `Parole captée…`, onglet `Filtré` et bouton `Masquer filtrés`.* | *Toutes les alertes de vol et de survie activables et réglables individuellement.* |

| Escouade P2P & Connexion Discord Sibylla | Optimiseur Star Citizen (sans stress-test) |
| :---: | :---: |
| <img src="assets/03_options_discord_p2p.png" alt="Interconnexion Escouade P2P UDP et Discord Sibylla" width="100%" /> | <img src="assets/04_optimiseur_sc.png" alt="Diagnostic matériel safe et sauvegarde Star Citizen en 1 clic" width="100%" /> |
| *Appairage automatique par salon vocal, UDP pair-à-pair HMAC-SHA256 et anti-Visiteur.* | *Diagnostic 2 s sans chauffe GPU, sauvegarde automatique et restauration 1 clic.* |

---

## 🚀 Ce qu'Oracle sait faire

### 1. 🧭 Un véritable ordinateur de bord proactif *(gRPC 20 Hz)*
Fini les crashs bêtes dans le noir, les sorties sans casque en atmosphère toxique ou les décollages à sec.

- **Anti-collision sol dynamique (GPWS)** — Calcule en continu votre temps avant impact *(altitude radar + vitesse verticale filtrée)* avec marge réglable de **5 à 15 s** *(défaut : 10 s)*.
- **Météo sol brut à l'atterrissage** — Respirabilité *(rappel casque)*, température extérieure, recommandation tenue *grand froid* (`< -30 °C`) ou *haute chaleur* (`> 50 °C`), radiations et gravité. *Silencieux en station / zone safe.*
- **Checklist Pré-Vol automatique** — Dès la prise de commandes, contrôle les **leurres vides** (`Decoy`/`Noise`), le **Quantum Fuel < 50 %**, l'**Hydrogène < 25 %** et la **coque < 95 %**.
- **Rappels train (sortie & rentrée) & phares** — Alerte visuelle et vocale en approche si le train est rentré (ou phares éteints) **et** après décollage si le train reste sorti. **100 % conforme CIG** : zéro action autonome, vous restez seul maître des commandes.
- **Déséquilibre boucliers (`> 50 %`)** — Alerte visuelle et vocale si l'écart entre la face la plus faible et la plus haute dépasse **50 %** *(réglable `10–85 %`)*. Si vos boucliers descendent de façon homogène (`≤ 50 %`), Oracle vous laisse tranquille.
- **Pyro Alerte Max / Code Rouge** — Tout le système **Pyro** *(y compris Ruin Station, Checkmate, Orbituary et leurs hangars)* est classé zone dangereuse et verrouille automatiquement le mode combat **R2**.
- **Géoposition dynamique vocale** — Demandez *« Où suis-je ? »*, *« Où est-ce que je suis ? »* ou *« Où sommes-nous ? »* : Oracle vous annonce en direct votre lieu, hiérarchie stellaire, statut sécurité/Pyro, vaisseau/état, transit Quantum, altitude radar, cap cardinal et météo locale.
- **VTOL gravité lourde** — Alerte au-dessus de `1,2 G` réservée aux **vaisseaux lourds / cargo / industriels / capitaux** *(chasseurs légers exclus)*.
- **Sentinelle survie interne** — Alerte immédiate si `support-vie`, `refroidissement` ou `gravité artificielle` tombe hors ligne `≥ 3 s` en vol.
- **Chrono thermique & radiations** — Suit la dérive réelle de température corporelle (`°C/min`) et les radiations pour vous prévenir **avant** hypothermie, coup de chaleur ou dose létale.
- **Sentinelle Hangar** — Rappel anti-oubli de *Store* uniquement après 30 s à pied en zone armistice *(zéro faux positif au décollage)*.

### 2. 🎙️ Copilote vocal chirurgical, Mode R2D2 & Mode Multicrew
- **328 commandes nodales françaises + Codex intégré (64 vaisseaux)** — Dites *« Raconte-moi une blague »*, *« Demande l'autorisation de décollage »*, *« Sally ? »* ou *« Vitesse du Starfarer »* naturellement, sans réciter un script rigide.
- **Push-to-Talk zéro bruit parasite** — Silence numérique pur hors appui micro : **Discord, votre clavier et le bruit de la pièce ne polluent jamais la reconnaissance**. Fin de parole rapide *(400 ms)* et fenêtre de grâce généreuse *(1,8 à 2,6 s)*.
- **Reconnaissance phonétique française ajustée** — *« Sally »* compris sans faux match sur *« salue »*, normalisation automatique des traits d'union (`raconte-moi` = `raconte moi`), option **Groq Whisper** intégrée pour un STT neuronal ultra-libre.
- **Zéro silence trompeur** — Pastille temps réel **`Parole captée…`** / **`Reçu`** / **`Filtré`** en pied de fenêtre, onglet **`Filtré (N)`** et bouton **`Masquer filtrés`** *(actif par défaut)* pour garder le journal `Tout` parfaitement épuré.
- **Mode Combat R2D2 automatique & Code Rouge Escouade (Leader)** — Bascule en bips tactiques dès le premier engagement ou à l'entrée dans **Pyro**. Le **Leader** peut dire *« Alerte rouge »*, *« Alerte max »*, *« Code rouge »* ou *« Mode combat »* pour déclencher l'alerte et passer l'Oracle de **toute l'équipe** en mode combat instantanément *(et « Code vert » / « Fin de combat » pour lever l'alerte)*.
- **Mode Multicrew (Discord)** — Coupe automatiquement les dialogues et Wikipédia dès que vous jouez en vocal à `≥ 2` humains *(bots musicaux ignorés)*, tout en gardant **les alertes vitales** *(intrus à bord, oubli hangar, tirs entrants, survie)*.

### 3. 🛡️ Escouade P2P directe & Overlay 0 Mo VRAM
- **Communication directe P2P UDP** — Chiffrement **HMAC-SHA256** et découverte STUN : aucune donnée de combat ne transite par un serveur central.
- **Appairage Discord Sibylla (anti-Visiteur)** — Connexion OAuth2 sécurisée, accès réservé aux rôles autorisés, détection automatique du salon vocal et **1 152 membres Sibylla** intégrés pour distinguer alliés et inconnus en temps réel.
- **Coordination tactique & invitations temps réel** — Auto-détection du Handle Star Citizen depuis la télémétrie (normalisation auto des tags `(@...)`), invitations d'escouade directes via relais Vercel Blob privé (**bannière d'acceptation sur l'écran principal + overlay Win32 + bip sonore**), homme à terre, intrus `[Même vaisseau]`, coéquipier engagé en combat, vérification même serveur *(Shard)*, alignement des missions partagées, CrimeStat d'escouade, maillon faible logistique *(QT / H2 / leurres / coque)* et **transfert de Lead en 1 clic** + carnet d'amis.
- **Overlay Escouade Win32 GDI (0 Mo VRAM)** — Barre **verticale ou horizontale**, déplaçable en bloc puis verrouillable *(click-through)*, presets **Médecin / Leader / Pilote**, texte monochrome + 1 pastille de sévérité par pilote.

### 4. 📊 Boîte Noire, Session aUEC/h & Optimiseur SC sans risque
- **Bilan de session en direct** — Gains/pertes **aUEC** et rentabilité **aUEC/h**, mémoire du **point de respawn (Medbed)** et **boîte noire 250 événements**.
- **Diagnostic serveur & matériel** — Santé serveur sur moyenne glissante **120 s** *(seuil `< 10 FPS`)*, goulot **CPU vs GPU** par zone et **discernement métier automatique** *(Mining, Salvage, Turret, Scanning, Refuel)*.
- **Optimiseur Star Citizen 100 % safe** — Diagnostic rapide **1 à 2 s** *(aucun stress-test thermique GPU)*, sauvegarde automatique complète avant toute retouche et restauration en **1 clic**.

<details>
<summary><strong>🔍 Voir les détails de sécurité, confidentialité & conformité CIG</strong></summary>

- **100 % conforme CGU Cloud Imperium Games** : lecture passive de la télémétrie officielle gRPC et de `Game.log`, zéro injection mémoire, zéro hook DirectX, zéro macro autonome, zéro appui touche à la place d'un autre joueur.
- **Installateur officiel sans droits administrateur** : Inno Setup `asInvoker`, chiffrement **AES-256-GCM** déchiffré uniquement en mémoire après validation de la clé personnelle, certificat **Ed25519** lié à la machine *(empreinte SHA-256 irréversible)*, zéro donnée personnelle embarquée dans les binaires.
- **Mises à jour automatiques au lancement** : téléchargement chiffré vérifié **SHA-256 + Ed25519**, remplacement atomique NTFS avec rollback automatique et préservation totale de vos réglages et sauvegardes — sans jamais désinstaller ni retaper votre clé.
- **Scan Windows Defender vérifié à chaque version** : **0 menace** détectée par `MpCmdRun.exe` sur tous les exécutables et l'installateur.
- **RGPD strict** : aucune base de données personnelle en jeu ; présence P2P éphémère en RAM *(TTL 35 s)* ; audits matériels strictement opt-in, sans IP ni identifiant personnel, avec droit à l'effacement.

</details>

---

## 📦 Installation en 3 étapes

1. **Demandez votre clé personnelle (`SIBYLLA-…`)** — Oracle est **gratuit mais strictement privé** : obtenez votre clé unique auprès de **Skill2Cochon (Sibylla)**.
2. **Téléchargez et lancez l'installateur** — Récupérez **`Oracle-Setup-1.0.5.exe`** *(10,68 Mo)* depuis les **[Releases officielles](https://github.com/Skill2Cochon/Oracle/releases/latest)**, acceptez la licence privée, saisissez votre clé : l'installation s'effectue dans `%LOCALAPPDATA%\Programs\Oracle` **sans droits administrateur** et s'ouvre en **fenêtre unique sans console CMD**.
3. **Activez la télémétrie Star Citizen** — Activez la télémétrie officielle dans les options du jeu (`127.0.0.1:2942`), choisissez votre micro et votre bouton Push-to-Talk : **Oracle est prêt**. Toutes les futures mises à jour s'installent **automatiquement au démarrage**.

### Vérification d'intégrité (`SHA-256`)

```powershell
Get-FileHash .\Oracle-Setup-1.0.5.exe -Algorithm SHA256
```

| Fichier officiel | Taille | Empreinte SHA-256 |
| :--- | :---: | :--- |
| **`Oracle-Setup-1.0.5.exe`** | `10,68 Mo` | `c20a8b2ab2f701be56ddffd1ad7fc329fcff5b191a303461d307e8e35614cf8a` |
| **`Oracle-Payload-1.0.5.enc`** | `7,31 Mo` | `eb1c7183c1f6d8d53088c6d2dd69fd5e426160bf7c4aae7a178a2ccff2a6a846` |

---

## 📜 Licence & Indépendance

Oracle *(by Sibylla)* est un logiciel **gratuit mais strictement privé** (*© 2026 Skill2Cochon / Corporation Sibylla — Tous droits réservés*).  
Toute copie, partage de clé, redistribution, ingénierie inverse ou exploitation commerciale est strictement interdite — voir [LICENSE.md](LICENSE.md).

*Oracle est un outil communautaire indépendant. Il n'est ni affilié, ni approuvé, ni sponsorisé par Cloud Imperium Games (CIG) ou Roberts Space Industries (RSI). Star Citizen est une marque déposée de Cloud Imperium Rights LLC.*
