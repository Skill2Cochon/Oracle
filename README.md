# Oracle (by Sibylla)

**Le copilote vocal et tactique de la corporation Sibylla pour Star Citizen — gratuit, sans VoiceAttack, ultra-léger et pensé pour la conformité CIG.**

Vous connaissiez **Sally 5.0** sur VoiceAttack ? **Oracle** en est le successeur natif : **Sally 5.0** et **R2-TAC** réunis dans une seule application Windows déjà pré-configurée (audio, alertes, escouade, commandes vocales françaises) — sans acheter VoiceAttack ni sacrifier vos performances en jeu.

---

## Dernière version : `v1.0.15`

- **Téléchargement officiel** : [Oracle-Setup-1.0.15.exe](https://github.com/Skill2Cochon/Oracle/releases/tag/v1.0.15) (`19,92 Mo`, sans droits administrateur)
- **Mises à jour quasi instantanées (≤ 15 s)** : notification automatique intégrée dès publication (toast visuel discret en combat, zéro coupure audio intrusive) et mise à jour sans désinstaller.
- **Nouveautés v1.0.15** :
  - **Overlay Win32 ↔ Oracle unifiés (source unique)** : même télémétrie locale temps réel, mêmes rôles automatiques, en-têtes `◆ Escouade (N)` en vue Commandant, biseaux parallèles `−16,5°` et translucidités ~68 % harmonisées.
  - **Alignement mission multi-membres fiable** : si le Leader n'a pas de contrat actif, Oracle affiche de façon cohérente le contrat actif d'un membre de l'escouade (`Contrat actif (<pseudo>) : ...`).
  - **Notifications épurées sans doublon `PERSO` / `ESCOUADE`** : la portée s'affiche uniquement via la pastille `[PERSO]` / `[ESCOUADE]` dans Oracle, tandis que les titres overlay restent nets (`Zone tactique`, `Portes ouvertes`, `Anti-collision sol`).
  - **UX Discord OAuth2 propre** : page d'information claire si la connexion Discord OAuth2 n'est pas encore activée côté serveur (le code d'escouade manuel reste disponible immédiatement).
  - **Continuité `v1.0.14` / `v1.0.13`** : Tablette Wi-Fi LAN à chaud (zéro QR `127.0.0.1`), P2P ultra-basse latence (RTT/NAT live), délai de grâce `30 s` missions, anti-doublon combat et onglet `Notifications` dédié.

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
| **Poids de l'installateur** | **19,92 Mo** | Variable + packs | 500 Mo à 9 Go |
| **Configuration** | **Clé en main + vocale FR** | Manuelle complexe | Manuelle / cloud |
| **Mises à jour** | **Automatiques (≤ 15 s)** | Manuelles | Manuelles |
| **Conformité CIG & AV** | **0 macro auto · 0 injection · 0 menace Defender** | Selon profils | Risques de faux positifs |

---

## Intégrité & sécurité

- Chaque release est chiffrée (**AES-256-GCM**) et liée à votre poste par certificat personnel délivré par Sibylla.
- **SHA-256 `Oracle-Setup-1.0.15.exe`** : `998c8afc1f74f17b4f583ab1c4b85814208c6d08e2abef813996c0f4ad1cd419`
- **SHA-256 `Oracle-Payload-1.0.15.enc`** : `2af06c073695072e82773c7f95cea72c0e6330a1ef59e63d34a9b1465f98b0b5`
- **Audit binaire anti-PII** : **0 occurrence**.
- Scan **Windows Defender (`MpCmdRun.exe`)** : **0 menace détectée**.
- **Site officiel** : https://oracle-sibylla.vercel.app/

---

*Oracle (by Sibylla) — outil communautaire privé développé par **Skill2Cochon** pour la corporation Sibylla. Aucun code source public.*