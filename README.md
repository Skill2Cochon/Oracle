# Oracle (by Sibylla)

**Le copilote vocal et tactique de la corporation Sibylla pour Star Citizen — gratuit, sans VoiceAttack, ultra-léger et pensé pour la conformité CIG.**

Vous connaissiez **Sally 5.0** sur VoiceAttack ? **Oracle** en est le successeur natif : **Sally 5.0** et **R2-TAC** réunis dans une seule application Windows déjà pré-configurée (audio, alertes, escouade, commandes vocales françaises) — sans acheter VoiceAttack ni sacrifier vos performances en jeu.

---

## Dernière version : `v1.0.11`

- **Téléchargement officiel** : [Oracle-Setup-1.0.11.exe](https://github.com/Skill2Cochon/Oracle/releases/tag/v1.0.11) (`19,85 Mo`, sans droits administrateur)
- **Mises à jour automatiques légères** : pré-contrôle statique discret toutes les 30 minutes (aucune connexion serveur inutile) ; mise à jour intégrée sans désinstaller.
- **Nouveautés v1.0.11** :
  - **Overlays `.sq-blade` unifiés, multi-lignes & déplaçables (Drag & Drop)** : notifications et escouade partagent la même lame biseautée `16 px` ARGB32 (0 Mo VRAM, clic traversant). Retour à la ligne automatique **sans aucune troncature**, titres **100 % en français humain** (aucun identifiant technique interne), déplacement libre multi-écrans (coordonnées négatives prises en charge), aperçu instantané et commandes vocales FR.
  - **Alertes plus intelligentes & zéro faux positif lors des manœuvres** : corrélation des transitions `SCM ↔ NAV ↔ Stealth`, bascules d'alimentation, changements de siège et recharges lentes sur gros vaisseaux. Les alertes vitales de combat restent **instantanées (0 ms)**.
  - **Escouade P2P bidirectionnelle & secours E2EE renforcé** : résolution du problème de réception UDP Windows sur certains routeurs/NAT (dont Free), preuve bidirectionnelle `punch`/`pong` **rétrocompatible avec `v1.0.10`**, **toujours zéro port à ouvrir**, et secours HTTPS chiffré de bout en bout (E2EE) amélioré.
  - **Fondation Linux (Alpha)** : premières bases pour **Wine / Proton / Lutris / LUG-Helper** (détection des installations Star Citizen et guide préparatoire ; pas encore d'installateur graphique Linux).
  - **Conformité CIG & mode Silencieux verrouillé** : zéro action autonome en jeu, **import manuel explicite** de la passphrase locale, mode Muet strictement verrouillé même en combat/Code Rouge, licence officielle CIG Telemetry SDK incluse (`NOTICE_CIG_SDK.txt`).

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
| **Poids de l'installateur** | **19,85 Mo** | Variable + packs | 500 Mo à 9 Go |
| **Configuration** | **Clé en main + vocale FR** | Manuelle complexe | Manuelle / cloud |
| **Mises à jour** | **Automatiques (CDN léger)** | Manuelles | Manuelles |
| **Conformité CIG & AV** | **0 macro auto · 0 injection · 0 menace Defender** | Selon profils | Risques de faux positifs |

---

## Intégrité & sécurité

- Chaque release est chiffrée (**AES-256-GCM**) et liée à votre poste par certificat personnel délivré par Sibylla.
- **SHA-256 `Oracle-Setup-1.0.11.exe`** : `f3bd34ca2c0f2fe2cce8a1e93025554a8b2301a4aff498ae90bb34d036731e72`
- **SHA-256 `Oracle-Payload-1.0.11.enc`** : `a9569c787de447c4f4495dcbd9320a6d08b0c7b6f480fa987174ff9299af7123`
- **Audit binaire anti-PII** : **0 occurrence**.
- Scan **Windows Defender (`MpCmdRun.exe`)** : **0 menace détectée**.
- **Site officiel** : https://oracle-sibylla.vercel.app/

---

*Oracle (by Sibylla) — outil communautaire privé développé par **Skill2Cochon** pour la corporation Sibylla. Aucun code source public.*
