# TP5 — Sécurité web : contrôle d'accès & authentification (OWASP Juice Shop)

**Diego Ducamp — `HE202573`**
**Cible :** OWASP Juice Shop v20.3.0 en **mode CTF**, `http://127.0.0.1:3001` uniquement (local, isolé).
**Outils :** Burp Suite, `ffuf`.

> **Authentification** = prouver *qui on est* ; **autorisation** = *ce qu'on a le droit de faire*. Le TP4 attaquait la saisie (injection) ; ici on attaque **l'autorisation** une fois connecté.
> **Preuve de réussite CTF :** l'API `/api/Challenges` marque chaque défi `solved:true` — **5 défis résolus** (`traces/defis-resolus.txt`).

---

## Mission 1 — Regarder le panier d'un autre client (IDOR)
**Requête :** `GET /rest/basket/1` avec **mon** token (mon compte = UserId 25). Le serveur me montre le panier dont je **donne le numéro**, sans vérifier qu'il est à moi → j'accède au panier d'autrui. *(`traces/m1-idor-basket.txt`)*
**Défense.** À **chaque requête**, vérifier que l'objet appartient à l'utilisateur connecté (contrôle au niveau de l'objet). C'est une **IDOR** (A01).

## Mission 2 — Se connecter en administrateur (mdp faible + pas de rate limiting)
**Requête :** `POST /rest/user/login` en boucle avec `ffuf`, `password=FUZZ` depuis rockyou, contre `admin@juice-sh.op`. Le serveur **ne limite rien** ; le mot de passe est **`admin123`** (ligne 90 006 de rockyou). *(`traces/m2-ffuf-hit.txt`)*
**Défense (A07).** Deux fautes cumulées : **mot de passe faible** + **absence de rate limiting** → politique mdp, **rate limiting**, **MFA**, pas de compte par défaut.

## Mission 2b — Rester admin avec son propre compte (Mass Assignment)
**Requête :** `POST /api/Users` avec, dans le JSON, le champ **`"role":"admin"`** ajouté.

**Preuve (Burp Repeater) — `"role":"admin"` injecté à gauche, réponse `201 Created` avec `"role":"admin"` à droite :**

![Burp — mass assignment role admin](captures/burp-mass-assignment-admin.png)

> Compte **id=26** créé avec `role:admin` → défi **Admin Registration** résolu. **Mon propre compte est administrateur** (persistance d'accès même si l'admin change son mot de passe). *(`traces/m2b-register-admin.txt`, `m2b-role.txt`)*

**Mécanisme.** L'appli **recopie en bloc** les champs du client (*mass assignment*), `role` compris.
**Défense.** **Liste blanche** des champs acceptés ; `role` **fixé côté serveur**. ATT&CK : **T1136 Create Account** (Persistence).

## Mission 3 — Passer une commande qui vous enrichit (logique métier)
**Requêtes :** `PUT /api/BasketItems/{id}` avec **`quantity:-100`**, puis checkout. L'API **accepte** la quantité négative (`HTTP 200`) → commande à **total négatif** (défi **Payback Time**). *(`traces/m3-negative-qty.txt`, `m3-checkout.txt`)*
**Mécanisme.** Le validateur de **type** passe (−100 est un nombre), mais **aucune règle métier** n'est vérifiée.
**Défense (A06 Insecure Design).** Valider la **règle métier côté serveur** : `quantité > 0`, `total ≥ 0`.

## Deux catégories de plus (défis 1★)
- **A10 — erreur bavarde.** `GET /rest/qwertz` → **stack trace** avec chemins internes. *(`traces/a10-verbose-error.txt`)*
- **A02 — métriques exposées.** `GET /metrics` → endpoint **Prometheus** sans contrôle. *(`traces/a02-metrics.txt`)*

---

## La défense, en un tableau
| Attaque | Ce qui l'a permise | Défense (côté serveur) |
|---|---|---|
| Panier d'un autre (IDOR) | un identifiant client suffit à accéder à l'objet | vérifier la propriété de l'objet, **à chaque requête** |
| Connexion admin (mdp faible) | mdp faible + **aucune limite** de tentatives | politique mdp, **rate limiting**, MFA |
| Compte admin fabriqué (mass assignment) | le serveur recopie un `role` envoyé par le client | **liste blanche**, `role` fixé côté serveur |
| Commande truquée (A06) | quantité négative acceptée | valider la **règle métier** (quantité > 0, total ≥ 0) |

**Racine commune :** l'appli a **fait confiance à une valeur fournie par le client** (identifiant, champ, jeton) au lieu de la vérifier. Le contrôle d'accès se décide **côté serveur, deny by default, revérifié à chaque requête**.

---

📂 Requêtes/réponses réelles + preuve CTF (`defis-resolus.txt`) : [`traces/`](traces/)
