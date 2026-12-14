# TP4 — Sécurité web : quand une donnée devient une instruction (OWASP Juice Shop)

**Diego Ducamp — `HE202573`**
**Cible :** OWASP Juice Shop v20.3.0 en Docker, `http://127.0.0.1:3001` **uniquement** (local, isolé).
**Outils :** Burp Suite (Proxy + Repeater), sqlmap, john.

> Fil rouge : **à quel moment ma donnée devient-elle une instruction exécutée ?**
> Méthode : chaque attaque est une **requête HTTP modifiée** puis rejouée (dans Burp Repeater, et en `curl` pour tracer).

---

## Mission 1 — Se connecter en admin sans mot de passe (SQL injection)

**Requête :** `POST /rest/user/login`, champ **email = `' OR true--`**, mot de passe quelconque.

**Preuve (Burp Repeater) — requête injectée à gauche, réponse `200 OK` + token admin à droite :**

![Burp — SQLi login bypass](captures/burp-sqli-login.png)

> La réponse contient `"umail":"admin@juice-sh.op"` → **connecté en administrateur**. Login normal (mauvais mdp) → `HTTP 401`. *(`traces/m1-login-normal.txt`, `m1-login-sqli.txt`)*

**Mécanisme.** L'appli construit `... WHERE email = '<ma saisie>' AND password = '...'`. Mon `'` **ferme la chaîne email**, `OR true` rend la condition **toujours vraie**, et `--` **commente** la vérification du mot de passe. Ma donnée est devenue **du code SQL**.
**Défense.** **Requête paramétrée** (la saisie reste un paramètre, jamais collée au code) + compte DB aux **droits minimaux**. Échapper à la main ne suffit pas.

---

## Mission 2 — Lire plus que la boutique n'affiche (SQL injection UNION)

**Requête :** `GET /rest/products/search?q=<payload>`.

1. **Erreur contrôlée** : `q='` → `HTTP 500 SQLITE_ERROR` qui **dévoile la requête** (confirme l'injection). *(`traces/m2-search-error.txt`)*
2. **Nombre de colonnes** : en testant, seul **10** ne provoque plus l'erreur.
3. **UNION** : `qwert')) UNION SELECT id,email,password,'4'…'10' FROM Users--` → **24 comptes** (email + **hash MD5**) remontent. *(`traces/m2-union-comptes.txt`, `m2-union-raw.json`)*
4. **sqlmap** confirme : *parameter q injectable, UNION, **10 columns**, SQLite*. *(`traces/m2-sqlmap.txt`)* → même conclusion que le raisonnement manuel (*sqlmap amplifie une hypothèse, il ne la devine pas*).

**Défense.** Requête paramétrée **+ messages d'erreur avares** (une erreur SQL en clair donne le nombre de colonnes à l'attaquant).

### Bonus — Du hash au mot de passe
Mots de passe = **MD5 sans sel**. `john --format=Raw-MD5` + rockyou → **4 mots de passe en 1 seconde** *(`traces/bonus-cracked.txt`)* :

| Compte | Mot de passe |
|---|---|
| admin@juice-sh.op | **admin123** |
| jim@juice-sh.op | **ncc-1701** |
| ethereum@juice-sh.op | **private** |
| demo | **demo** |

> **Pourquoi si rapide ?** MD5 est **rapide et sans sel** (milliards d'essais/s, rainbow tables). **Parade :** hash **lent et salé** (bcrypt / argon2).

---

## Mission 3 — Faire exécuter mon code chez un autre (XSS)

- **DOM XSS (ma page)** : `<iframe src="javascript:...">` dans la recherche → exécuté dans **ma** page.
- **XSS stockée (chez l'admin)** : création d'un compte dont **l'email contient le payload**. `POST /api/Users` → `HTTP 201`, compte id=25 ; `/api/Users` renvoie l'email **stocké tel quel, non encodé**. *(`traces/m3-register.txt`, `m3-stored-proof.txt`)* → quand **l'admin** ouvre la liste, **son** navigateur exécute mon code.

**Qui exécute quoi ?** DOM : moi → moi. Stockée : moi → l'appli stocke → **la victime** exécute en consultant la donnée. Le stockage change l'**ampleur**.
**Défense.** **Encodage en sortie selon le contexte** (HTML ≠ attribut ≠ JS) + cookies **HttpOnly** + **CSP**.

---

## La défense, en un tableau
| Attaque | Ce qui l'a permise | Défense |
|---|---|---|
| SQL injection (login, UNION) | saisie mélangée au code SQL | **requête paramétrée** + droits DB minimaux |
| XSS (DOM, stockée) | sortie réaffichée **sans encodage** | **output encoding** + **CSP** |
| Hash cassé | MD5 **rapide, sans sel** | **bcrypt/argon2** (lent + salé) |

**À retenir :** ne jamais croire la saisie, **neutraliser en sortie**, donner le **moins de droits** possible ; distinguer le **transport (HTTPS)** de la **sécurité applicative**.

---

📂 Requêtes/réponses réelles : [`traces/`](traces/)
