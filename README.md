# 🛡️ Sécurité des réseaux — Travaux pratiques

**EPHEC — BAC 3** · **Diego Ducamp** (`HE202573`)

Recueil des 7 TP du cours de sécurité des réseaux : OSINT, reconnaissance, attaques réseau, sécurité web, exploitation et défense (blue team). Chaque dossier contient un **README détaillé** (mécanisme → preuve → défense), les **captures d'écran** et les **traces réelles** produites pendant le TP.

> ⚠️ **Cadre.** Tous les TP ont été réalisés dans un environnement **Kali Linux (WSL2)** contre des **cibles de laboratoire volontairement vulnérables et isolées** (conteneurs Docker, adresses privées / `localhost`). **Aucune action n'a visé un système réel ou un tiers.** Contenu à but **pédagogique** uniquement.

<sub>Dernière mise à jour : 14/12/2026</sub>

---

## 📚 Les 7 TP

| # | TP | Thème | Points clés | Outils |
|---|----|-------|-------------|--------|
| 1 | [**OSINT & reconnaissance passive**](tp1/) | Fuite d'informations | 10 flags, métadonnées EXIF, fichiers cachés, phishing kit | exiftool, binwalk, zbarimg, SET |
| 2 | [**Reconnaissance réseau**](tp2/) | Surface d'attaque | Carte de 7 cibles, CVE-2021-41773, backdoor vsftpd | nmap, smbclient, snmpwalk, searchsploit |
| 3 | [**Attaques réseau**](tp3/) | ARP · DNS · TCP | MITM telnet, DNS poisoning, SYN flood | scapy, tcpdump, Wireshark |
| 4 | [**Sécurité web (1)**](tp4/) | Injections | SQLi (login + UNION), XSS stockée, crack MD5 | Burp Suite, sqlmap, john |
| 5 | [**Sécurité web (2)**](tp5/) | Contrôle d'accès | IDOR, mass assignment, logique métier | Burp Suite, ffuf |
| 6 | [**Exploitation & post-exploitation**](tp6/) | Chaîne d'intrusion | RCE → pivot → escalade root → 2 flags | Metasploit |
| 7 | [**Défendre (blue team)**](tp7/) | Forensic & D3FEND | Analyse PCAP, parades Colonial Pipeline | tshark, capinfos, MITRE D3FEND |

---

## 🧩 Fil rouge du cours

Un même principe revient d'un TP à l'autre : **ne jamais faire confiance par défaut**.

- **Une donnée fournie par le client n'est pas une instruction** (SQLi, XSS, mass assignment) ni une preuve d'identité (IDOR).
- **Un protocole sans authentification se laisse imiter** (ARP, DNS) ou **épuiser** (SYN flood).
- **Ce qui défend** est presque toujours la base : **vérifier l'origine**, **chiffrer**, **segmenter**, **appliquer le moindre privilège**, **patcher**, et ajouter la **MFA**.

---

## 🗂️ Organisation d'un dossier de TP

```
tpN/
├── README.md      → l'analyse (mécanisme · preuve · défense)
├── captures/      → captures d'écran commentées
└── traces/        → sorties réelles des commandes (scans, logs, PCAP…)
```

---

*Travaux réalisés dans le cadre du cursus EPHEC. Les cibles « ACME », les labos SEED et OWASP Juice Shop sont des environnements d'entraînement conçus pour être attaqués.*
