# TP1 — Commandes & résultats (à reproduire dans la VM Kali)

> Lance ces commandes dans ta VM après `docker compose up -d` (cible sur `http://localhost:8080`).
> Chaque bloc indique le **résultat attendu** (vérifié sur la cible). Prends 2–3 captures des plus parlantes.

## Mission 0 — lancer la cible
```bash
git clone https://github.com/xavierdubruille/secu_tp.git
cd secu_tp/TP1-osint/cible && docker compose up -d && docker ps
# puis ouvrir http://localhost:8080
# récupérer les fichiers localement pour l'analyse :
mkdir -p ~/tp1-files && cd ~/tp1-files
for f in notes.txt logo.png qr.png siege.jpg equipe-2024.jpg procedure-vpn.docx rapport-2025.pdf; do
  wget -q http://localhost:8080/files/$f ; done
```

## Flag 1 — code source (mission 1)
```bash
curl -s http://localhost:8080/index.html | grep -i flag
# -> <!-- TODO (KH) ... flag ACME{html_source_oublie} -->
```

## Flag 2 — robots.txt -> backup (mission 1)
```bash
curl -s http://localhost:8080/robots.txt            # Disallow: /interne-old/
curl -s http://localhost:8080/interne-old/ | grep -i flag
# -> ACME{robots_cache_le_backup}
# (+ mémo : webmail & VPN = même mdp que la session Windows, pas de MFA)
```

## Flag 3 — base64 (mission 2/3)
```bash
curl -s http://localhost:8080/files/notes.txt
echo "QUNNRXtiYXNlNjRfZmFjaWxlX2FfbGlyZX0=" | base64 -d
# -> ACME{base64_facile_a_lire}
```

## Flag — métadonnées PDF (mission 2)
```bash
exiftool rapport-2025.pdf
# Author: j.lefevre   Producer: Microsoft Word 2019
# Keywords: ACME{pdf_metadata_auteur}
```

## Flag — métadonnées + chemin interne DOCX (mission 2)
```bash
unzip -o procedure-vpn.docx -d docx_out
cat docx_out/docProps/core.xml      # creator / lastModifiedBy = m.vandenberghe
cat docx_out/word/document.xml | sed 's/<[^>]*>/ /g'
# -> chemin : C:\Users\m.vandenberghe\Documents\acme\procedures\vpn.docx
# -> ACME{docx_chemin_interne}
```

## Flag — EXIF + GPS siege.jpg (mission 2)
```bash
exiftool siege.jpg
# Make Apple / Model iPhone 13 / Artist Sophie Maes / DateTime 2025:03:12 08:47:00
# GPS Position : 50.6694 N, 4.6144 E  -> Louvain-la-Neuve
# UserComment : ACME{exif_garde_tout}
```
> Carte : https://www.google.com/maps?q=50.669400,4.614400

## Flag — le Post-it SUR la photo equipe-2024.jpg (mission 2)
```bash
exiftool equipe-2024.jpg    # Artist s.maes, "Reunion equipe IT - migration VPN"
# PUIS : ouvrir l'image et zoomer sur le Post-it jaune (haut-droite)
# -> WiFi invités / SSID ACME-Guest / mdp ACME{zoom_sur_le_post_it}
```
> Voir `postit_zoom.png` (zoom du Post-it) dans ce dossier.

## Flag — fichier caché dans logo.png (mission 3)
```bash
file logo.png            # PNG... mais il y a un ZIP concaténé
binwalk logo.png         # signature Zip archive à l'offset ~6989
binwalk -e logo.png      # extrait -> secret.txt
cat _logo.png.extracted/secret.txt
# -> ACME{binwalk_zip_planque}
```
> Voir `logo_zip_secret.txt` dans ce dossier.

## Flag — QR code (mission 3)
```bash
zbarimg qr.png
# -> QR-Code:WIFI:S:ACME-Guest;T:WPA;P:ACME{qr_code_scanne};;
```
> Voir `qr_decode.txt` dans ce dossier.

## Flag 10 — phishing kit SET (mission 6) — EN VM ISOLÉE, identifiants bidons
```bash
sudo setoolkit
# 1) Social-Engineering Attacks -> 2) Website Attack Vectors
# -> 3) Credential Harvester Attack Method -> 2) Site Cloner
# écoute: 127.0.0.1   |   URL à cloner: http://localhost:8080/webmail.html
# ouvrir la page clonée, taper test / test123 -> identifiants s'affichent dans la console SET
# Observation clé : l'URL (IP de SET) et l'absence de HTTPS trahissent le faux portail.
```

---
### À faire toi-même (données perso — NE PAS passer à une IA)
- **haveibeenpwned.com** : ton e-mail a-t-il fuité ?
- **epieos.com** : quels services liés à ton e-mail ?
- `sherlock TON_PSEUDO` : comptes oubliés ?
