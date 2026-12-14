# TP2 — Reconnaissance réseau & surface d'attaque (ACME)

**Diego Ducamp — `HE202573`**
**Position d'observation :** Kali (WSL2), hôte des deux réseaux Docker du labo (`172.21.0.0/24` DMZ et `172.22.0.0/24` LAN). Reconnaissance **active**, **cibles locales uniquement**.

> Objectif : dresser la carte des services exposés, les identifier (version), et montrer d'où vient le risque — sans jamais sortir du laboratoire.

---

## Carte observée (7 cibles réelles)

| IP | Service / version | Remarque |
|---|---|---|
| `172.21.0.10` | **Apache httpd 2.4.69** (80) | NSE : méthode **TRACE** activée |
| `172.21.0.11` | **OpenSSH 8.9p1** (22) | 80 fermé |
| `172.21.0.13` | **Redis 7.4.11** (6379, **sans auth**) | **hors du top-1000** → invisible au scan par défaut |
| `172.21.0.14` | **aucun port ouvert** (hôte « silent ») | « sans service » non prouvé (UDP/tous ports non testés) |
| `172.22.0.12` | **MySQL 8.0.43** (3306) | — |
| `172.22.0.13` | **Samba smbd 4** (139, 445) | — |
| `172.22.0.14` | **SNMP** community `public`, `sysName = enum-edge-router-01` | UDP : un scan **TCP seul l'aurait manqué** |

> Les passerelles `.1` qui répondent sont des **interfaces de Kali**, pas des cibles d'ACME.
> *Preuves : `traces/scan-dmz.txt`, `scan-lan.txt`, `scan-redis.txt`, `scan-snmp-udp.txt`, `scan-nse-default.txt`, `hostdisco-*.txt`.*

**SYN vs connect (`-sS` / `-sT`).** Même résultat sur `172.21.0.11`, mais `-sS` exige **root** et laisse peu de traces applicatives, `-sT` ouvre une **connexion complète** (plus visible dans les logs). Une absence dans les logs applicatifs **ne prouve pas** que le réseau n'a rien vu. *(`traces/scan-syn.txt`, `scan-connect.txt`)*

---

## Constat 1 — Secret en clair dans MySQL (Credential Access)

Avec le compte admin **fourni** (`root`/`enumR0ot`), la table `system_config` contient `backup_pw = BaK-2024-c0ld!` en clair (+ salaires/IBAN dans `salaries`). Recoupé avec SMB, ce mot de passe désigne le compte de service `adminservice`. *(`traces/mysql-dump.txt`)*
**Nuance honnête :** lire la donnée avec `root` **ne prouve pas** qu'un invité y accède, et je n'ai **pas testé** ce mot de passe ailleurs.
**Défense :** jamais de secret en clair en base → coffre / secret manager ; moindre privilège.

## Constat 2 — Apache 2.4.49 vulnérable au path traversal (CVE-2021-41773)

Bannière `Server: Apache/2.4.49 (Unix)` → `searchsploit` identifie *« Path Traversal »*. Requête normale `GET /etc/passwd` → **404** ; requête encodée `/icons/.%2e/.%2e/.%2e/.%2e/etc/passwd` → **200** et renvoie `/etc/passwd`.

**Preuve (capture avec matricule) :**

![CVE-2021-41773 path traversal — matricule HE202573](captures/cve-apache-matricule.png)

- **Impact limité à la lecture** : `/etc/passwd` ne contient pas les mots de passe (ils sont dans `/etc/shadow`) → ceci **ne démontre pas** l'obtention d'un shell.
- **Lien TP1 :** `%2e` = un point **encodé**, pas chiffré — *« encoder n'est pas chiffrer »*.
- **Défense :** mettre à jour (≥ 2.4.51), `Require all denied` par défaut. Vérifier : la même requête renvoie **403/404** après patch. *(`traces/m3-banner.txt`, `m3-searchsploit.txt`, `m3-normal.txt`, `m3-traversal.txt`, `m3-logs.txt`)*

---

## Constats complémentaires

- **SMB — invité vs compte.** `public` lisible **en invité** (`policy.txt`) ; `staff` **refusé en invité** mais lisible avec `jdoe/Summer2024!`. La fuite n'est pas « SMB ouvert » mais le **contenu publié** (le partage public nomme déjà `adminservice`). *(`traces/smb-*.txt`)*
- **SNMP — secret trivial.** Community `public` → tout le profil de l'équipement (Cisco IOS 2901, `enum-edge-router-01`, « HQ Datacenter - Rack 12 »). *(`traces/snmp-system.txt`)* → community non triviale ou **SNMPv3**.
- **Capture réseau (PCAP).** 51 paquets : la community `public` apparaît **en clair** (SNMPv2c non chiffré) + les **SYN du scan** visibles. *(`traces/reseau.pcapng`, `pcap-snmp-community.txt`, `pcap-syn.txt`)* — un secret plus long ne corrigerait pas l'**absence de chiffrement**.
- **Extension (mission 4).** `vsftpd 2.3.4` : un `USER` finissant par `:)` déclenche la **backdoor** → port **6200** → shell **`uid=0(root)`**. *(`traces/m4-*.txt`)* — différence avec le constat 2 : ici **contrôle du système**, pas seulement lecture.

---

## Que corriger en premier ?

1. **Patcher Apache 2.4.49** (CVE-2021-41773) — exploitable à distance **sans authentification**, risque le plus immédiat.
2. **Retirer les secrets en clair** (MySQL) et **cloisonner/authentifier** les services internes (Redis sans auth, SNMP `public`).
3. **Vérifier sans casser l'usage** : rejouer la commande qui a prouvé la faille (elle doit échouer) en conservant les accès légitimes.

---

📂 Toutes les sorties réelles (Nmap, SMB/MySQL/SNMP, PCAP, CVE) : [`traces/`](traces/)
