# TP1 — OSINT & reconnaissance passive (cible ACME-BE)

**Diego Ducamp — `HE202573`**
**Cible :** copie locale de la vitrine **ACME-BE** (`http://localhost:8080`), PME fictive.
**Démarche :** OSINT **passif** uniquement — on lit ce qui est publié, on ne force rien. Chaque trouvaille est sourcée (fichier + méthode).

> Objectif : se mettre dans la peau d'un fraudeur qui prépare une attaque par e-mail (fraude au CEO) à partir de **tout ce que l'entreprise laisse traîner** en ligne.

---

## 1. Reconnaissance du site

La vitrine donne déjà l'organigramme, le **format des adresses e-mail** et, dans le code source, un premier secret oublié.

| Page d'accueil | Page Équipe |
|---|---|
| ![Vitrine ACME-BE](captures/01-vitrine-accueil.png) | ![Page équipe](captures/02-page-equipe.png) |

- **Personnes & rôles :** Jean Lefevre (CEO), Sophie Maes (Resp. IT), Karim Haddad (Développeur).
- **Format e-mail déduit :** `initiale.nom@acme-be.example` → permet de reconstruire **toutes** les adresses.

Dans le **code source** (`Ctrl+U`) de la page d'accueil, un commentaire oublié révèle un flag **et** l'existence d'une sauvegarde interne :

![Source HTML avec flag](captures/03-source-html-flag.png)

> `ACME{html_source_oublie}` + mention de `/interne-old/` (backup) → confirmé ensuite par `robots.txt` (qui **révèle** le dossier au lieu de le cacher).

---

## 2. Métadonnées & fichiers piégés

Les fichiers de la médiathèque (`/files/`) fuient bien plus que leur contenu visible.

### EXIF d'une photo — auteur + GPS + flag
`exiftool siege.jpg` : iPhone 13, **Artist = Sophie Maes**, **GPS 50.6694, 4.6144 → Louvain-la-Neuve**, et le flag dans le champ `UserComment`.

![EXIF siege.jpg](captures/04-exif-siege-gps.png)

### Base64 + métadonnées PDF/DOCX
Un jeton base64 (`notes.txt`), l'auteur du PDF (`j.lefevre`) et un chemin interne dans le `.docx` → **3 flags** d'un coup.

![base64 + pdf + docx](captures/05-base64-pdf-docx.png)

### Un Post-it visible *sur* la photo
Le flag n'est pas dans les métadonnées mais **dans l'image elle-même** (il faut *regarder*, pas seulement analyser) : mot de passe du WiFi invités.

![Post-it WiFi](captures/06-postit-wifi.png)

### Fichier caché par concaténation (binwalk)
`logo.png` contient une **archive ZIP concaténée** après l'image → extraction avec `dd` + `unzip`.

![binwalk ZIP caché](captures/07-binwalk-zip.png)

### QR code
`zbarimg qr.png` → QR WiFi contenant un flag.

![QR code décodé](captures/08-qr-code.png)

---

## 3. Phishing kit — Credential Harvester (SET, mission 6)

Avec `setoolkit`, clonage du portail **webmail** d'ACME pour fabriquer une fausse page de connexion qui **capture les identifiants** saisis. ⚠️ Tout reste **local et isolé**, identifiants bidons (`test@test.com` / `test123`), aucun lien envoyé à personne.

| Clonage du webmail (SET) | Fausse page servie sur `127.0.0.1` |
|---|---|
| ![SET site cloner](captures/09-set-clone.png) | ![Fausse page webmail](captures/10-fausse-page-webmail.png) |

Résultat — les identifiants saisis sur la fausse page sont **capturés** côté attaquant :

![SET credentials capturées](captures/11-set-credentials-capturees.png)

> **Ce qui trahit le faux portail :** l'**URL** (une IP ≠ le vrai domaine) et l'**absence de HTTPS**. Le rendu visuel, lui, est identique.
> **Ce qui protège :** la **MFA** (le mot de passe seul ne suffit plus) et un **gestionnaire de mots de passe** (il ne remplit rien sur un faux domaine).

---

## Les 10 flags

| # | Flag | Où | Comment |
|---|---|---|---|
| 1 | `ACME{html_source_oublie}` | `index.html` | Commentaire HTML (`Ctrl+U`) |
| 2 | `ACME{robots_cache_le_backup}` | `/interne-old/index.html` | Repéré via `robots.txt` |
| 3 | `ACME{base64_facile_a_lire}` | `files/notes.txt` | `base64 -d` |
| 4 | `ACME{docx_chemin_interne}` | `procedure-vpn.docx` | `unzip` → `word/document.xml` |
| 5 | `ACME{pdf_metadata_auteur}` | `rapport-2025.pdf` | `exiftool` (Keywords) |
| 6 | `ACME{exif_garde_tout}` | `siege.jpg` | `exiftool` (UserComment) |
| 7 | `ACME{binwalk_zip_planque}` | `logo.png` | `binwalk` / `dd` + `unzip` |
| 8 | `ACME{qr_code_scanne}` | `qr.png` | `zbarimg` |
| 9 | `ACME{zoom_sur_le_post_it}` | `equipe-2024.jpg` | Regarder la photo (pas les métadonnées) |
| 10 | *(mission 6 — SET)* | VM isolée | Clonage `webmail.html` + capture `test/test123` |

**Personne cachée** (travaille chez ACME mais absente du site public) : **M. Vandenberghe**, administrateur système — présent seulement dans les métadonnées du `.docx`, dans `notes.txt` et dans `/interne-old/`.

---

## Le profil de la cible, vu par le fraudeur

| Question du fraudeur | Réponse | Source |
|---|---|---|
| Qui convaincre de faire un virement ? | **Nadia Peeters** (compta, paie le **vendredi**) | `contact.html` |
| Au nom de qui écrire ? | **Jean Lefevre, CEO** | `equipe.html`, `blog.html` |
| Quelle adresse imiter ? | `j.lefevre@acme-be.example` (format déduit + auteur du PDF) | `equipe.html` + EXIF |
| Quand frapper ? | **17→20 nov** (CEO au salon, « joignable uniquement par e-mail »), un **vendredi** | `blog.html` |
| Quel portail ? | `webmail.html`, en **HTTP clair, sans MFA** | `webmail.html`, `/interne-old/` |

**Maillon le plus facile à casser pour ACME :** une **double validation hors-bande** des virements (un simple appel téléphonique sur un numéro connu casse la fraude au CEO), + **MFA** sur le webmail.

---

## Recommandations pour ACME

1. **Métadonnées & fichiers publics** — nettoyer tous les fichiers avant publication (`mat2`, `exiftool -all=`), désactiver l'autoindex de `/files/`, supprimer `/interne-old/`, ne jamais mettre de secret dans un commentaire HTML.
2. **Accès** — webmail + VPN en **HTTPS + MFA** ; arrêter le couple identique session/VPN/webmail et le mot de passe admin partagé.
3. **Anti-phishing (fraude au CEO)** — **double validation hors-bande** de tout virement, surtout quand le demandeur se dit « joignable uniquement par e-mail » ; sensibiliser à **vérifier l'URL et le HTTPS**.

---

📄 Commandes reproductibles : [`commandes-et-resultats.md`](commandes-et-resultats.md) · Preuves texte : [`traces/`](traces/)
