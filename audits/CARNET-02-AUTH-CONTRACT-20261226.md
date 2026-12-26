# DIGIY CARNET-02 — Contrat d'accès et recette isolée

Date : 2026-12-26  
Statut : candidat d'audit uniquement — aucune migration, aucun déploiement, aucune fusion.  
Branche : `audit/carnet-02-access-contract-20261226`

## 1. Périmètre et règles inviolables

- Le produit visible et métier est **DIGIY CARNET** ; PAY est un identifiant technique historique, pas le produit à vendre.
- Conserver les noms RPC, tables, colonnes, clés de stockage et données historiques tant qu'une migration contrôlée ne les remplace pas.
- Ne jamais réactiver un droit PAY pour autoriser CARNET.
- Ne jamais modifier les lignes PAY historiques ni supprimer les fonctions PAY communes pendant cette recette.
- Le candidat doit être testé sur une base isolée. Les tests sur CORE ne sont pas autorisés.
- Aucun déploiement, aucune fusion GitHub, aucun changement de production sans GO humain distinct.

## 2. Constat factuel relevé dans CORE en lecture seule

### 2.1 Deux autorités différentes

La fonction `public.digiy_carnet_owner_has_access()` existe. Elle autorise :
- le compte fondateur actif (`digiy_admins.label = 'Founder'`) ;
- ou un dossier `product_code='carnet-pro'` et `plan_code='carnet-pro'`, avec `status='valide'`, `payment_status='confirme'` et `bat_status='accepte'`, correspondant à l'e-mail du JWT.

**Mais cette fonction n'est pas appelée par la chaîne d'accès utilisée par le client CARNET actuellement inspecté.**

### 2.2 Chaîne réellement utilisée par le client

Le fichier `carnet-master-test/assets/carnet-store.js` appelle `digiy_carnet_my_access(p_slug)`. Cette RPC :
1. exige `auth.uid()` ;
2. lit le téléphone dans `digiy_profiles` ;
3. délègue à `digiy_pay_pro_check_access(p_slug, phone)`.

Or `digiy_pay_pro_check_access` exige une ligne de souscription dans `digiy_subscriptions_public` avec `module='PAY'`, le même slug et le même téléphone, puis appelle `digiy_has_access(phone, 'PAY')`.

Donc la vraie porte du client reste PAY, même si une fonction d'autorisation CARNET indépendante existe.

### 2.3 Comptages non nominatifs relevés

- Dossiers d'adhésion portant `product_code='carnet-pro'` ou `plan_code='carnet-pro'` : 0.
- Souscriptions historiques `PAY` dans `digiy_subscriptions` : 2.
- Ces comptages ne prouvent ni l'identité ni l'activité d'un adhérent réel ; aucun compte de recette ne doit être inventé.

### 2.4 Deux défauts d'isolation à traiter dans le candidat

- `digiy_pay_pro_list_movements` filtre les mouvements par slug seulement. Le wrapper CARNET `digiy_carnet_list_movements` lui délègue après contrôle PAY, mais le helper ne filtre ni le téléphone ni `source_module='CARNET'`. Risque de mélanger des lignes du même slug appartenant à un autre téléphone ou à PAY.
- `digiy_carnet_delete_movement(p_slug, p_id)` délègue à `digiy_pay_pro_delete_movement`, qui supprime par identifiant et slug seulement, sans vérifier le téléphone ni `source_module='CARNET'`.

Le wrapper `digiy_carnet_delete_movement_source` possède, lui, un filtre téléphone + slug + `source_module='CARNET'`. Le candidat doit aligner les chemins de lecture/suppression sur cette isolation stricte.

## 3. Contrat cible à éprouver — sans l'implémenter ici

Une seule autorité CARNET, fondée sur l'utilisateur authentifié et le dossier d'adhésion :
- identité issue de `auth.uid()` et de l'utilisateur Auth correspondant ; ne pas utiliser `user_metadata` modifiable par l'utilisateur comme preuve de droit ;
- fondateur : compte explicitement actif dans `digiy_admins` ;
- adhérent : dossier CARNET correspondant à l'e-mail de l'identité Auth, avec les deux codes produit/plan attendus, dossier validé, paiement confirmé et BAT accepté ;
- abonnement : `subscription_status='actif'` et `paid_until > now()` obligatoires pour un adhérent ; suspension, résiliation, échéance passée ou valeur d'échéance absente refusent l'accès ;
- slug demandé lié au dossier autorisé ; aucun accès par simple connaissance d'un slug ;
- refus par défaut si identité, profil ou dossier est absent ou ambigu.

Les fonctions CARNET doivent appeler cette autorité unique. Les fonctions PAY historiques conservent leur propre autorité PAY et leur comportement existant.

### Séparation des données

Toutes les opérations CARNET doivent limiter les lignes à la combinaison exacte :
`slug + téléphone authentifié normalisé + source_module='CARNET'`.
Les opérations de suppression doivent aussi vérifier cette combinaison, pas seulement l'UUID et le slug.

Le stockage historique partagé `digiy_pay_movements` est conservé. Les helpers PAY qui réimposent le droit PAY ne doivent pas être appelés tels quels par CARNET ; le candidat doit isoler les opérations CARNET sans modifier le comportement PAY.

## 4. Matrice de recette obligatoire sur base isolée

| Cas | Préparation isolée | Résultat attendu |
|---|---|---|
| A — adhérent valide | identité Auth liée au dossier CARNET validé, paiement confirmé, BAT accepté, abonnement actif et non expiré | accès CARNET autorisé |
| B — autre utilisateur | utilisateur authentifié sans dossier correspondant | refus |
| C — expiré | dossier autrement valide, `paid_until <= now()` | refus |
| D — suspendu | dossier autrement valide, `subscription_status='suspendu'` | refus |
| E — résilié | dossier autrement valide, `subscription_status='resilie'` | refus |
| F — incomplet | paiement non confirmé ou BAT non accepté ou statut non validé | refus |
| G — slug étranger | adhérent A demande le slug de B | refus |
| H — non authentifié | aucun `auth.uid()` | refus |
| I — fondateur actif | compte fondateur actif | accès fondateur autorisé |
| J — fondateur désactivé | compte fondateur inactif | refus |
| K — isolation lecture | mêmes slug, téléphone différent et/ou `source_module='PAY'` | aucune ligne étrangère retournée |
| L — isolation suppression | UUID d'un mouvement PAY ou d'un autre téléphone présenté à CARNET | aucune suppression |
| M — idempotence | même `source_id` CARNET soumis deux fois | une seule ligne, réponse idempotente |
| N — non-régression PAY | jeux PAY fictifs préexistants dans la base isolée | mêmes droits et mêmes lignes après tests CARNET |

Pour chaque test : capturer le résultat brut, vérifier le nombre de lignes avant/après et exécuter les scénarios d'écriture dans une transaction annulée (`ROLLBACK`) ou avec des fixtures jetables.

## 5. Contrôles techniques avant toute proposition de fusion

- `SECURITY DEFINER` : `search_path` fixé et objets qualifiés par schéma.
- ACL explicites : aucun droit `EXECUTE` anonyme non nécessaire sur les fonctions d'autorisation ou de mutation.
- Vérification d'identité dans chaque point d'entrée ; ne pas considérer `TO authenticated` comme une autorisation suffisante.
- Aucune fonction CARNET ne doit appeler indirectement `digiy_pay_pro_check_access` ou un helper PAY qui l'appelle.
- Lecture et suppression limitées à la même clé d'isolation.
- Vérifier les appels frontend existants et préserver les noms RPC utilisés tant que le contrat n'a pas été validé.
- Exécuter les tests et les contrôles Supabase Security/Performance/Health sur la branche isolée seulement.

## 6. État d'exécution

- Audit CORE : lecture seule effectuée.
- Branche GitHub isolée : créée.
- Candidat de contrat : documenté dans cette branche.
- Tests PostgreSQL isolés : **NON EXÉCUTÉS**.
- Branche/base Supabase de développement : **NON CRÉÉE** ; la création d'une branche Supabase peut générer des coûts horaires et nécessite une validation du coût.
- CORE, fonctions Edge, VPS et site public : **NON MODIFIÉS**.
- Aucun test n'est déclaré PASS avant exécution réelle sur la base isolée.

## 7. Condition de reprise

La suite commence par obtenir un environnement PostgreSQL isolé sans données de production, ou une branche Supabase de développement après affichage et validation explicite de son coût. Ensuite seulement : implémenter le candidat dans cet environnement, exécuter A à N, produire les preuves, contre-expertise et PV. Aucun merge ni déploiement dans cette mission.
