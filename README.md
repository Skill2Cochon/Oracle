# Oracle (by Sibylla)

**Le copilote vocal et tactique de la corporation Sibylla pour Star Citizen — gratuit, sans VoiceAttack, ultra-léger et pensé pour la conformité CIG.**

Vous connaissiez **Sally 5.0** sur VoiceAttack ? **Oracle** en est le successeur natif : **Sally 5.0** et **R2-TAC** réunis dans une seule application Windows déjà pré-configurée (audio, alertes, escouade, commandes vocales françaises) — sans acheter VoiceAttack ni sacrifier vos performances en jeu.

---

## Dernière version : `v1.0.18`

- **Téléchargement officiel** : [Oracle-Setup-1.0.18.exe](https://github.com/Skill2Cochon/Oracle/releases/tag/v1.0.18) (`18,28 Mo`, sans droits administrateur)
- **Mises à jour quasi instantanées (≤ 15 s)** : notification automatique intégrée dès publication (toast visuel discret en combat, zéro coupure audio intrusive) et mise à jour sans désinstaller.
- **Nouveautés v1.0.18** :
  - **Overlays & notifications limités à Star Citizen** : masquage automatique dès que vous quittez la fenêtre du jeu (détection lecture seule compatible EAC, exceptions propres en mode Glisser et aperçu manuel).
  - **Escouades cohérentes & menus déroulants stables** : équipe initiale au nom de l'escouade, listes déroulantes Commandant stables pendant les rafraîchissements, icônes 2-tons nettes et pseudo complet en taille `S`.
  - **Première installation silencieuse par défaut** : mode **Muet**, écoute vocale coupée et toutes les alertes désactivées au premier lancement.
  - **Onglet unifié `Réglages → Connexion`** : **Star Citizen** (télémétrie 20 Hz, clé locale & dossier du jeu) au-dessus de **Discord** (OAuth2, Handle & escouade).
  - **Continuité `v1.0.17` / `v1.0.16`** : 254 silhouettes vectorielles 3D embarquées hors-ligne, overlay FPS discret, éditeur `/profiles`, gestion d'escouade Commandant et 1 800+ variantes vocales FR.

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
| **Poids de l'installateur** | **18,28 Mo** | Variable + packs | 500 Mo à 9 Go |
| **Configuration** | **Clé en main + vocale FR** | Manuelle complexe | Manuelle / cloud |
| **Mises à jour** | **Automatiques (≤ 15 s)** | Manuelles | Manuelles |
| **Conformité CIG & AV** | **0 macro auto · 0 injection · 0 menace Defender** | Selon profils | Risques de faux positifs |

---

## Intégrité & sécurité

- Chaque release est chiffrée (**AES-256-GCM**) et liée à votre poste par certificat personnel délivré par Sibylla.
- **SHA-256 `Oracle-Setup-1.0.18.exe`** : `74d564514a91db91d602148203f2e05c74b02711baa2e5289b472a2a2c59daa9`
- **SHA-256 `Oracle-Payload-1.0.18.enc`** : `692cb422c5efe68667b8b1c426c8506c7421ad1eff6fa2f48ec8967408cb7e3f`
- **Audit binaire anti-PII** : **0 occurrence**.
- Scan **Windows Defender (`MpCmdRun.exe`)** : **0 menace détectée**.
- **Site officiel** : https://oracle-sibylla.vercel.app/

---

*Oracle (by Sibylla) — outil communautaire privé développé par **Skill2Cochon** pour la corporation Sibylla. Aucun code source public.*