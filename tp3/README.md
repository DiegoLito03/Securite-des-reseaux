# TP3 — Attaques réseau : ARP, DNS, TCP

**Diego Ducamp — `HE202573`**
**Environnement :** Kali (WSL2), labos **SEED** en Docker, réseaux `10.9.0.0/24` / `10.8.0.0/24` **uniquement** (aucune action hors VM).

> Fil rouge : *sur quoi repose la confiance d'un protocole, et l'attaquant peut-il l'imiter ?*

---

## Exercice 1 — ARP cache poisoning + MITM telnet
**Labo :** SEED ARP_Attack. A = `10.9.0.5` (`36:03:51:2c:5c:19`), B = `10.9.0.6` (`0a:51:f5:76:30:da`), M (attaquant) = `10.9.0.105` (`22:0d:03:62:61:4f`).

**Fait.** Depuis M, envoi en boucle de **requêtes ARP forgées** (scapy) : « 10.9.0.6 est à la MAC de M » vers A, et l'inverse vers B. IP forwarding activé + capture `tcpdump`, puis A ouvre une session **telnet** vers B.

**Observé.**
- Cache ARP de A **avant** : `10.9.0.6 → 0a:51:f5:76:30:da` (vraie MAC de B). *(`traces/e1-arp-A-before.txt`)*
- Cache ARP de A **après** : `10.9.0.6 → 22:0d:03:62:61:4f` (**MAC de M**). Idem sur B → M est **au milieu**. *(`traces/e1-arp-A-after.txt`, `e1-arp-B-after.txt`)*
- Dans la capture, le mot de passe telnet **`dees`** et les commandes sont **en clair**.

**Preuve — Wireshark « Follow TCP Stream » de la session telnet interceptée :**

![Wireshark — identifiants telnet en clair](captures/wireshark-telnet-creds.png)

> On lit `login: seed` et `Password: dees` : telnet transmet tout en clair, et M, placé au milieu, les capture. *(`traces/e1-telnet.pcap`, `e1-telnet-creds.txt`)*

**Compris.** ARP n'a **aucune authentification** : une machine croit la dernière réponse reçue. Telnet transmet **en clair**.
**Ce qui aurait empêché le vol :** chiffrer le canal (**SSH**) — l'attaquant ne verrait que des octets illisibles.
**Défense :** entrées ARP statiques / **Dynamic ARP Inspection** + chiffrement applicatif.
**ATT&CK :** T1557.002 + T1040. **CIA : Confidentialité** (et Intégrité).

---

## Exercice 2 — DNS cache poisoning
**Labo :** SEED DNS_Local. user = `10.9.0.5`, résolveur = `10.9.0.53`, attaquant host mode. Cible **`www.example.net`**, IP injectée **`10.0.2.5`**.

**Fait.** `dns_sniff_spoof.py` (scapy) adapté à l'interface réelle : il **sniffe** les requêtes `udp/53` et renvoie une **réponse forgée** (A = 10.0.2.5 + faux NS), plus rapide que le vrai serveur.

**Observé.**
- `dig www.example.net` côté **utilisateur → `A 10.0.2.5`** (l'attaquant). *(`traces/e2-dig-after.txt`)* → la **victime est trompée**.
- Le **cache du serveur** contient la **vraie** IP (`104.20.21.8`) **signée DNSSEC**. *(`traces/e2-dns-cache.txt`)*

**Compris.** DNS fait confiance à la **première réponse** qui correspond à l'ID/question.
**Nuance importante :** `example.net` étant **signé DNSSEC**, le résolveur **valide et refuse** le faux pour **sa** cache → la poison touche la requête immédiate de la victime, pas durablement un cache validant.
**Défense :** **DNSSEC**, ports/IDs source aléatoires.
**ATT&CK :** T1557. **CIA : Intégrité**.

---

## Exercice 3 — SYN flood (déni de service)
**Labo :** SEED TCP_Attacks. Victime = `10.9.0.5` (**`tcp_syncookies=0`** + iptables qui **drop les SYN-ACK** → les half-open s'accumulent).

**Fait.** SYN flood en **Python/scapy** : SYN vers `10.9.0.5:23` avec **IP source et port aléatoires**. Mesure du backlog + test d'une connexion légitime.

**Observé.**
- **Avant** : `SYN_RECV = 0`, User1 se connecte. *(`traces/e3-synrecv-before.txt`)*
- **Pendant** : `SYN_RECV = 129` (backlog **saturé**), **User2 ne peut plus se connecter**. *(`traces/e3-synrecv-during.txt`, `e3-legit-during.txt`)*
- **Après arrêt** : `SYN_RECV → 0`, User2 **se reconnecte**. *(`traces/e3-synrecv-after.txt`)*

**Compris.** Le serveur réserve des ressources **dès le SYN** (half-open en attente du ACK). En noyant la file de SYN jamais confirmés, les demandes légitimes n'ont plus de place.
**Pourquoi le labo désactive une protection :** avec `tcp_syncookies=1`, le noyau ne réserve rien avant le ACK → le flood devient inoffensif. On la désactive pour **rendre l'attaque visible**.
**Défense :** **SYN cookies**, rate limiting, backlog plus grand.
**ATT&CK :** T1499.001. **CIA : Disponibilité**.

---

## Synthèse — ce que les trois attaques ont en commun
Les trois exploitent une **confiance implicite** : ARP croit l'annonce, DNS croit la réponse, TCP réserve avant de vérifier. La défense suit le même principe : **authentifier / valider l'origine** (ARP statique/DAI, DNSSEC, SYN cookies), **chiffrer** quand c'est possible (SSH), **limiter les ressources**. Chaque position d'attaquant (au milieu / simple émetteur) menace un pilier **CIA** différent.

---

📂 Toutes les sorties réelles + le PCAP `e1-telnet.pcap` (ouvrable dans Wireshark) : [`traces/`](traces/)
