# Oracle (by Sibylla)

**Le copilote vocal et tactique de la corporation Sibylla pour Star Citizen — gratuit, sans VoiceAttack, ultra-léger et pensé pour la conformité CIG.**

Vous connaissiez **Sally 5.0** sur VoiceAttack ? **Oracle** en est le successeur natif : **Sally 5.0** et **R2-TAC** réunis dans une seule application Windows déjà pré-configurée (audio, alertes, escouade, commandes vocales françaises) — sans acheter VoiceAttack ni sacrifier vos performances en jeu.

---

## Dernière version : `v1.0.10`

- **Téléchargement officiel** : [Oracle-Setup-1.0.10.exe](https://github.com/Skill2Cochon/Oracle/releases/tag/v1.0.10) (`19,8 Mo`, sans droits administrateur)
- **Mises à jour automatiques légères** : pré-contrôle statique discret toutes les 30 minutes (aucune connexion serveur inutile) ; mise à jour intégrée sans désinstaller.
- **Nouveautés v1.0.10** :
  - **Conformité CIG renforcée** : retrait des outils d'optimisation et de benchmark, aucune action autonome en jeu, **import manuel explicite** de la passphrase locale et licence officielle CIG Telemetry SDK incluse (`NOTICE_CIG_SDK.txt`).
  - **Nouvel overlay Style 01 (« Lame Tactique Biseautée »)** : notifications ARGB32 ultra-nettes (0 Mo VRAM, clic traversant), icônes vectorielles, barre de compte à rebours et format compact discret.
  - **Mode Silencieux (Muet) & Multicrew Discord verrouillé** : zéro audio (ni Sally, ni R2, ni notifications) — les alertes s'affichent uniquement en overlay discret et le mode muet reste strictement verrouillé jusqu'à changement manuel explicite.
  - **Alertes entièrement configurables (interface & voix FR)** : seuils et délais réglables par carte conditionnelle ou à la voix (chiffres et mots français), anti-spam collision/proximité et **calibration automatique du zéro radar par vaisseau** (ex. RSI Galaxy : 12 m).
  - **Escouade P2P sûre & ultra-légère** : **zéro port à ouvrir** sur votre box, chiffrement **AES-256-GCM**, compression adaptative jusqu'à 20 Hz, secours HTTPS chiffré de bout en bout (E2EE) et **pop-up de consentement obligatoire** listant tous les membres actifs à chaque invitation.
  - **Cockpit gauche dédupliqué** (EVA / Vaisseau / Veille) et correction de l'état local sur l'overlay d'escouade.

---

## Comment fonctionne Oracle ? (Simple, sûr & transparent)

- **Lecture locale officielle** : Oracle lit uniquement l'API locale officielle Star Citizen (gRPC) et `Game.log`, une fois que vous avez explicitement importé votre passphrase locale.
- **Zéro risque anti-triche** : **0 injection**, **0 lecture mémoire**, **0 modification des fichiers du jeu**, **0 macro autonome**. Oracle vous informe et vous assiste — vous gardez toujours le contrôle total.
- **Réseau sûr sans configuration** : en escouade (100 % opt-in), les données passent en **P2P direct chiffré AES-256-GCM** sans ouvrir aucun port routeur ni modifier le pare-feu Windows. Si un réseau empêche le direct, un secours **HTTPS chiffré de bout en bout (E2EE)** prend le relais : aucun serveur ne lit vos données en clair.

---

## Conformité CIG & transparence RGPD

- **Conformité CIG Telemetry SDK** : les conditions officielles du *Star Citizen Telemetry SDK* sont incluses intégralement dans `NOTICE_CIG_SDK.txt` (affiché avant l'installation et copié dans le dossier de l'application).
- **Données privées & RGPD** :
  - **100 % local par défaut** : tant que vous ne rejoignez pas une escouade, aucune télémétrie de jeu ne quitte votre PC.
  - **Consentement explicite à chaque invitation** : une fenêtre affiche exactement tous les membres actifs qui recevront votre télémétrie avant que vous n'acceptiez ou ne refusiez.
  - **Zéro profilage, zéro revente, zéro mutualisation** entre joueurs.
  - **Signalisation éphémère en Union européenne** (chiffrement de bout en bout, aucune télémétrie en clair stockée).
  - **Droits d'accès, retrait & suppression** : révocation immédiate depuis l'application ou suppression complète par désinstallation.
- **Contact support, vie privée & signalement sécurité** : **Skill2Cochon / Sibylla** via [GitHub Issues](https://github.com/Skill2Cochon/Oracle/issues) (tout incident de sécurité lié au SDK CIG est traité sous **24 h**).

---

## Oracle face aux autres outils

| Critère | Oracle (by Sibylla) | VoiceAttack | Les autres outils d'assistance |
| :--- | :--- | :--- | :--- |
| **Prix** | **Gratuit (Sibylla)** | ~10 € (hors packs vocaux) | Variable / abonnements |
| **VRAM utilisée en jeu** | **0 Mo** | Faible | 4 à 8 Go |
| **Charge CPU au repos** | **~0,4 %** | Faible | 8 à 25 % |
| **Empreinte RAM** | **~55 Mo privés** | ~100 Mo | 1,5 à 6 Go |
| **Poids de l'installateur** | **19,8 Mo** | Variable + packs | 500 Mo à 9 Go |
| **Configuration** | **Clé en main + vocale FR** | Manuelle complexe | Manuelle / cloud |
| **Mises à jour** | **Automatiques (CDN léger)** | Manuelles | Manuelles |
| **Conformité CIG & AV** | **0 macro auto · 0 injection · 0 menace Defender** | Selon profils | Risques de faux positifs |

---

## Intégrité & sécurité

- Chaque release est chiffrée (**AES-256-GCM**) et liée à votre poste par certificat personnel délivré par Sibylla.
- **SHA-256 `Oracle-Setup-1.0.10.exe`** : `003f5c68c4edb85f59bb03888c21d96c31446b1012b5dda8a0ae27480af6994b`
- **SHA-256 `Oracle-Payload-1.0.10.enc`** : `632b8ad61f38a18d1819e8b330749f7156d946e0d28b87226ce3e2ddb1307459`
- **Audit binaire anti-PII** : **0 occurrence**.
- Scan **Windows Defender (`MpCmdRun.exe`)** : **0 menace détectée**.
- **Site officiel** : https://oracle-sibylla.vercel.app/

---

*Oracle (by Sibylla) — outil communautaire privé développé par **Skill2Cochon** pour la corporation Sibylla. Aucun code source public.*
