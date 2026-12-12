# Changelog / Journal des modifications

## 0.2.3-alpha.1 — 2026-12-12 — Mise à jour automatique

- Mise à jour automatique signée : vérification au lancement (après 10 s) puis toutes les 24 h, bandeau « Version X disponible » avec les nouveautés, « Installer » / « Plus tard », réglage « Rechercher les mises à jour automatiquement » et bouton « Rechercher maintenant ». Le binaire téléchargé n'est utilisé qu'après vérification de sa signature minisign (clé publique intégrée, signature liée au nom du fichier et à la version) ; l'ancien exécutable est conservé en `.old` puis supprimé au démarrage suivant. Sous Linux, une installation `.deb` (non modifiable) affiche un lien vers la version ; de même sous macOS si le dossier qui contient l'application (ex. /Applications) n'est pas inscriptible. Seule connexion ajoutée : GitHub.
- La publication d'une release joint désormais en CI l'installateur Windows, l'image macOS, le paquet Linux, `SHA256SUMS.txt` ainsi que les binaires signés (`.sig`) utilisés pour la mise à jour.
- Dernière installation manuelle : cette version est la première à contenir la mise à jour automatique ; les versions précédentes doivent être mises à jour à la main.

### English

- Signed automatic updates: check at launch (after 10 s) then every 24 h, an "Version X available" banner with release notes, "Install" / "Later", an "Check for updates automatically" setting and a "Check now" button. The downloaded binary is only used after its minisign signature is verified (embedded public key, signature bound to the file name and version); the previous executable is kept as `.old` and removed at next start. On Linux, a `.deb` install (read-only) shows a link to the release instead; so does macOS when the folder holding the app (e.g. /Applications) is not writable. The only added connection is GitHub.
- Publishing a release now attaches, from CI, the Windows installer, the macOS disk image, the Linux package, `SHA256SUMS.txt` and the signed binaries (`.sig`) used for updating.
- Last manual install: this is the first version containing automatic updates; earlier versions must be updated by hand.

## 0.2.2-alpha.1 — 2026-12-11 — Sécurité / Security

- `serde_json` 1.0.157 : corrige RUSTSEC-2026-0649, RUSTSEC-2026-0650 et RUSTSEC-2026-0659 (lecture de JSON non fiable). `serde` 1.0.230 (la 1.0.229 a été retirée). Aucune nouvelle fonctionnalité.
- `serde_json` 1.0.157: fixes RUSTSEC-2026-0649, RUSTSEC-2026-0650 and RUSTSEC-2026-0659 (untrusted JSON parsing). `serde` 1.0.230 (1.0.229 was yanked). No new features.

## 0.2.1-alpha

- Maintenance : `eframe` 0.38 et mise à jour des dépendances (PR #3), aucune nouvelle fonctionnalité / Maintenance: `eframe` 0.38 and refreshed dependencies (PR #3), no new features.

## 0.2.0-alpha

- Fix the macOS launch crash: HID enumeration now runs off the UI thread / Correction du plantage au lancement sur macOS : la détection HID s'exécute hors du fil d'interface.
- Render Chinese and Japanese with a system CJK font loaded on demand, and replace icons missing from the default fonts / Affichage du chinois et du japonais avec une police CJK du système chargée à la demande, et icônes manquantes remplacées.
- Add a demonstration mode for screenshots / Mode démonstration pour les captures.
- Rebuild the interface around connected-device cards, category previews, device details and explicit capability states / Nouvelle interface avec cartes des appareils connectés, aperçus par catégorie, fiches et état explicite des fonctions.
- Add profile duplication and validated JSON copy/restore / Duplication des profils et sauvegarde JSON locale validée.
- Move hardware commands to a worker thread so the interface stays responsive / Commandes matérielles exécutées hors du fil d'interface.
- Package Windows installer, macOS disk image and Linux Debian package in CI / Création en CI d'un installateur Windows, d'une image disque macOS et d'un paquet Debian Linux.

## 0.1.3-alpha

- Add experimental Windows HID++ 2.0 DPI and report interval controls, with feature and value checks plus read-back / Ajout du réglage expérimental du DPI et de l'intervalle sous Windows avec vérification des fonctions, des valeurs et du résultat.
- Keep unsupported Logitech devices visible without claiming hardware control / Les périphériques non pilotables restent visibles sans promesse de contrôle matériel.
- Handle an empty Windows PnP inventory and test repeated profile saving on Windows / Gestion d'un inventaire PnP vide et test de sauvegardes répétées sous Windows.

## 0.1.2-alpha

- RGB control defaults to off so rJb can own lighting; old settings inherit this safe default / Contrôle RVB désactivé par défaut pour laisser l'éclairage à rJb, y compris pour les anciens réglages.
- Separate Linux DPI, report interval and optional LED 0 color commands / Commandes Linux distinctes pour le DPI, l'intervalle et la couleur facultative de la LED 0.
- System USB/PnP inventory for Logitech cameras, wheels and other device classes / Inventaire USB/PnP des caméras, volants et autres catégories Logitech.
- Preserve an invalid settings file instead of overwriting it / Conservation d'un fichier de réglages invalide au lieu de l'écraser.
- Preserve multiple connected devices of the same product ID / Conservation de plusieurs périphériques ayant le même identifiant produit.

## 0.1.1-alpha

- Searchable catalog of 116 Logitech identifiers from pinned libratbag data / Catalogue consultable de 116 identifiants Logitech issus d'une révision fixée de libratbag.
- Device discovery distinguishes a known Linux driver entry from actual ratbagd availability / La détection distingue une entrée du catalogue Linux d'un périphérique réellement pilotable via ratbagd.

## 0.1.0-alpha

- Local Logitech USB HID discovery / Détection locale des périphériques USB HID Logitech.
- Local profile editor with eight interface languages / Éditeur de profils local en huit langues.
- Linux DPI and report interval support through ratbagd for compatible mice / Réglage du DPI et de l'intervalle sous Linux via ratbagd pour les souris compatibles.
- Initial cross-platform build and security checks / Premiers contrôles de compilation et de sécurité multiplateformes.
