# TP7 — Défendre (blue team : forensic réseau + D3FEND)

**Diego Ducamp — `HE202573`**
**Capture analysée :** `capture.pcapng` (jeu public de Chris Sanders, *Practical Packet Analysis*), **en lecture seule**. Outils : `sha256sum`, `tshark`/`capinfos`.

> **Question du jour :** toute l'année on a attaqué — qu'est-ce qui nous aurait arrêtés ?

---

## Vérification d'intégrité (SHA-256)
```
sha256sum capture.pcapng
3ef7a9011bcc2901080d3800d52fd5bb5cbcc1aeb8b5943bed3810868400aa58   ✅ identique à l'attendu
```
*(`traces/sha256.txt`)* **Ce que ça prouve :** que j'ai **le même fichier** (un seul bit changé → empreinte entièrement différente). Ça **ne prouve pas** l'**origine** : pour ça il faudrait une empreinte **de l'auteur, par un autre canal, signée**.

## Mission 1 — Lire la capture comme un défenseur
*(traces : `capinfos.txt`, `conversations-ip.txt`, `endpoints-ip.txt`, `scan-window.txt`)*

1. **Qui se parle ?** `172.16.0.8` (interne) et `64.13.134.52` (externe). `172.16.0.8` émet **1994 paquets**, n'en reçoit que **17** → c'est le **scanner**.
2. **Que fait-elle ?** Un **scan de ports TCP** de `64.13.134.52` : 1994 **SYN** sortants, très peu de réponses — signature d'un **SYN scan** (type nmap).
3. **Combien / en combien de temps ?** **1000 ports** entre `t=0` et `t≈5,14 s` → le **top-1000 nmap en ~5 s**.
4. **Lesquels répondent ?**
   - **SYN-ACK → ouvert** : **22 (SSH), 53 (DNS), 80 (HTTP)**.
   - **RST,ACK → fermé** : quelques-uns.
   - **Aucune réponse → filtré** : la grande majorité (pare-feu qui *drop*).
5. **Tactique ATT&CK.** Candidates : **Reconnaissance** (T1595) ou **Discovery** (T1046). **Ici : Reconnaissance / T1595** — le scan part d'un hôte interne vers une cible **EXTERNE** (hors de notre périmètre). Le critère : **d'où part l'action et vers quoi**.

**D3FEND pour T1595 :** **Network Traffic Analysis** (D3-NTA) détecte « 1 machine → 1000 ports en 5 s » ; **egress filtering** empêche l'hôte interne de scanner l'extérieur.
**Limite de D3FEND :** il relie attaque↔parades par **artefacts** mais ne **priorise pas**.

---

## Mission 2 — Choisir les parades d'un incident réel (Colonial Pipeline, mai 2021) — **LIVRABLE**
**Incident.** Rançongiciel **DarkSide**. Entrée par un **compte VPN inutilisé**, **mot de passe compromis**, **sans MFA**. Chiffrement de l'IT → arrêt de l'oléoduc 5 jours, rançon ~4,4 M$.

### Mes 4 parades D3FEND (nom · tactique · étape cassée)
| # | Parade (D3FEND) | Tactique | Étape cassée |
|---|---|---|---|
| 1 | **Multi-factor Authentication** (D3-MFA) | **Harden** | L'**entrée** : mdp volé mais sans 2ᵉ facteur → login VPN échoue. |
| 2 | **Account Deactivation / Credential Rotation** (D3-ANCI) | **Harden** | Le **compte VPN dormant** n'existerait plus. |
| 3 | **Network Traffic Analysis** (D3-NTA) | **Detect** | Le **login VPN anormal** est repéré tôt. |
| 4 | **Network Isolation — segmentation IT/OT** (D3-BDI) | **Isolate** | La **propagation** du rançongiciel est contenue. |

→ **3 tactiques** : Harden (1,2), Detect (3), Isolate (4).

### La parade qui, à elle seule, aurait bloqué l'entrée
**La MFA (D3-MFA, Harden).** L'attaque démarre sur **un mot de passe valide volé sur un compte sans second facteur**. Avec la MFA, **le mot de passe volé devient inutile** → pas de connexion VPN → pas de pied dans le réseau → pas de chiffrement ni d'arrêt.

### Comparaison avec le graphe MITRE D3FEND « Colonial Pipeline »
- **Présentes dans MITRE :** MFA et segmentation/isolation.
- **Ce que MITRE ajoute :** des parades **Restore/Evict** post-incident (sauvegardes hors-ligne, plan de reprise) — je m'étais concentré sur empêcher l'entrée.
- **Une des miennes pertinente hors graphe :** désactivation des comptes dormants (hygiène).

---

## Réponse à la question du jour
Ce qui nous aurait arrêtés, c'est rarement un super-outil : c'est **la base** — **MFA**, **hygiène des comptes**, **détection du trafic anormal**, **segmentation**. Sur Colonial comme sur nos 6 TP, la même racine : **ne pas faire confiance par défaut, vérifier l'identité, segmenter, détecter**.

---

📂 Sorties réelles de l'analyse : [`traces/`](traces/)
