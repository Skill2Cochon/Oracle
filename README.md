# Oracle (by Sibylla)

**Le copilote vocal et tactique de la corporation Sibylla pour Star Citizen — gratuit, sans VoiceAttack, ultra-léger et pensé pour la conformité CIG.**

Vous connaissiez **Sally 5.0** sur VoiceAttack ? **Oracle** en est le successeur natif : **Sally 5.0** et **R2-TAC** réunis dans une seule application Windows déjà pré-configurée (audio, alertes, escouade, commandes vocales françaises) — sans acheter VoiceAttack ni sacrifier vos performances en jeu.

---

## Dernière version : `v1.0.12`

- **Téléchargement officiel** : [Oracle-Setup-1.0.12.exe](https://github.com/Skill2Cochon/Oracle/releases/tag/v1.0.12) (`19,86 Mo`, sans droits administrateur)
- **Mises à jour quasi instantanées (≤ 15 s)** : notification automatique intégrée dès publication (toast visuel discret en combat, zéro coupure audio intrusive) et mise à jour sans désinstaller.
- **Nouveautés v1.0.12** :
  - **Refonte UX complète en 4 vues épurées (zéro doublon)** : en-tête fin 54 px sur une seule ligne (**`Cockpit`**, **`Escouade`**, **`Alertes & Voix`**, **`Réglages`**), pillule d'état unique, verrous 1-clic et **popover unique `Overlays`** (visibilité, à l'abri, aperçu 4 notifs, fenêtre escouade).
  - **Vue `Escouade` clarifiée** : bascule exclusive **`Lames | Tableau`** (plus de vues empilées) et accordéons *Carnet d'Amis* & *Connexion Discord* (les réglages d'overlay sont regroupés dans `Réglages` et le popover en-tête).
  - **Vue `Alertes & Voix`** : 3 sous-onglets (**`Alertes de vol`** avec sauvegarde automatique immédiate et options conditionnelles, **`Commandes vocales`**, **`Session & Diagnostic`** avec inspecteur avancé replié).
  - **Vue `Réglages` moderne** : barre latérale verticale à 4 sections, recherche instantanée et barre de sauvegarde visible uniquement lorsqu'une modification est en attente.
  - **Détection de mise à jour ≤ 15 s** : notification quasi immédiate dès la sortie d'une nouvelle version, avec alerte visuelle discrète même en plein combat (sans son parasite).
  - **Continuité `v1.0.11`** : overlays `.sq-blade` multi-lignes déplaçables (0 Mo VRAM, clic traversant, 100 % français), corrélation des manœuvres sans fausses alertes, escouade P2P AES-256-GCM bidirectionnelle avec secours E2EE et fondation Linux alpha.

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
| **Poids de l'installateur** | **19,86 Mo** | Variable + packs | 500 Mo à 9 Go |
| **Configuration** | **Clé en main + vocale FR** | Manuelle complexe | Manuelle / cloud |
| **Mises à jour** | **Automatiques (≤ 15 s)** | Manuelles | Manuelles |
| **Conformité CIG & AV** | **0 macro auto · 0 injection · 0 menace Defender** | Selon profils | Risques de faux positifs |

---

## Intégrité & sécurité

- Chaque release est chiffrée (**AES-256-GCM**) et liée à votre poste par certificat personnel délivré par Sibylla.
- **SHA-256 `Oracle-Setup-1.0.12.exe`** : `ee213119687876a4f15e241ea255ea9805848c0845a047312f2d03bb1100f0de`
- **SHA-256 `Oracle-Payload-1.0.12.enc`** : `315d4862c80b9f41dca54312f310f40bebc24faa595ea826e917b1bc9a3a645c`
- **Audit binaire anti-PII** : **0 occurrence**.
- Scan **Windows Defender (`MpCmdRun.exe`)** : **0 menace détectée**.
- **Site officiel** : https://oracle-sibylla.vercel.app/

---

*Oracle (by Sibylla) — outil communautaire privé développé par **Skill2Cochon** pour la corporation Sibylla. Aucun code source public.*