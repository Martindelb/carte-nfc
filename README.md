# Carte de visite NFC — Starter Pack (Option B)

Ce pack te donne une base prête pour **GitHub Pages** + un fichier **vCard (.vcf)**.

## Étapes rapides
1. Crée un compte GitHub (si besoin).
2. Crée un nouveau repo public, par ex. `carte-nfc`.
3. Téléverse **tous les fichiers** de ce dossier à la racine du repo.
4. Dans *Settings → Pages*, choisis **Deploy from a branch** puis **main / root**.
5. Ton site sera dispo sur `https://<ton-user>.github.io/carte-nfc/` dès le déploiement.
6. Édite `index.html` pour mettre **ton nom, poste, liens**, et changer `--primary` pour ta couleur.
7. Remplace `assets/logo.svg` par ton logo (même nom) ou modifie le chemin dans le HTML.
8. Édite `carte.vcf` avec tes infos (iOS/Android proposeront l’ajout aux contacts en l’ouvrant).
9. **Teste sur iPhone et Android** en ouvrant l’URL et en cliquant sur `Ajouter le contact`.
10. **Écris l’URL** dans ton tag NFC (NDEF → URL) avec NFC Tools / NXP TagWriter.

## NFC — écriture
- Type d’enregistrement : **URL** (ex: `https://<ton-user>.github.io/carte-nfc/`)
- Verrouillage (optionnel) : *Lock/Read-only* après tests (irréversible).
- Si ton tag est placé sur du **métal**, utilise un sticker **anti-métal**.

## Astuces
- Tu peux créer un QR code vers la même URL pour backup visuel.
- Pour suivre le trafic, ajoute Cloudflare Web Analytics (gratuit) ou un simple script de stats.

> Fichiers créés le 2025-11-12.
