# PV CARNET-02 — Recette isolée BEAUVILLE's Project

Date : 26 décembre 2026  
Projet : Supabase `BEAUVILLE's Project` — ref `qovwdxemfmgvjyfotatd`  
Organisation : DIGIY AFRICA  
Schéma de laboratoire : `carnet02_lab`  
Migration appliquée : `20261226173609_carnet02_isolated_lab_schema_and_fixtures`  
Branche GitHub de suivi : `audit/carnet-02-access-contract-20261226`

## 1. Verdict

**16/16 tests de logique métier passent dans l'atelier isolé.**

Le test a d'abord révélé un faux négatif dans l'expression du test de suppression propre : le moteur SQL pouvait évaluer le contrôle d'existence avant l'opération de suppression. Le test a été réécrit en étapes séquentielles (insérer, supprimer, vérifier l'absence), puis repassé avec succès. La fonction de suppression elle-même a également été appelée directement et a renvoyé `true`.

Ce résultat valide le contrat métier simulé, pas encore l'intégration à Supabase Auth/JWT, PostgREST, RLS ou au frontend réel.

## 2. Atelier et isolation

- Projet BEAUVILLE existant, état `ACTIVE_HEALTHY`.
- PostgreSQL 17.6.
- Aucun coût de branche Supabase engagé.
- Un utilisateur Auth existait avant l'intervention ; le comptage est toujours de 1 après la recette.
- Aucun bucket Storage créé.
- Aucun objet du schéma `public` créé ou modifié par cette recette.
- Aucune connexion, donnée ou fonction de DIGIY CORE modifiée.
- Les objets de test sont limités au schéma `carnet02_lab`.
- Le schéma a été révoqué de `PUBLIC`, `anon`, `authenticated` et `service_role` ; les vérifications confirment que `anon` et `authenticated` n'ont ni USAGE sur le schéma ni SELECT sur les tables.

## 3. Contenu du laboratoire

Tables :
- `actors` : identités fictives ;
- `founders` : statut fondateur fictif ;
- `admissions` : dossiers et états d'abonnement CARNET ;
- `pay_subscriptions` : droit PAY historique simulé ;
- `movements` : mouvements CARNET et PAY fictifs ;
- `test_results` : preuves des tests.

Fonctions :
- `carnet_has_access` : contrat d'accès CARNET ;
- `pay_has_access` : droit PAY séparé ;
- `carnet_list_movements` : lecture limitée à l'acteur, au slug, au téléphone et à la source CARNET ;
- `carnet_delete_movement` : suppression limitée à la même clé d'isolation ;
- `carnet_insert_movement` : insertion idempotente par source_id.

Fixtures : 7 acteurs fictifs, 8 dossiers, 1 abonnement PAY, 5 mouvements de départ.

## 4. Résultats

| Test | Cas | Verdict |
|---|---|---|
| A | Adhérent valide | PASS |
| B | Utilisateur sans dossier | PASS |
| C | Abonnement expiré | PASS |
| D | Abonnement suspendu | PASS |
| E | Abonnement résilié | PASS |
| F | Paiement, BAT ou échéance incomplets | PASS |
| G | Slug d'un autre adhérent | PASS |
| H | Identité absente | PASS |
| I | Fondateur actif | PASS |
| J | Fondateur inactif | PASS |
| K | Isolation de lecture | PASS — 1 ligne attendue, 1 retournée |
| L | Suppression d'un mouvement étranger ou PAY | PASS — refus, lignes conservées |
| M | Idempotence source_id | PASS — même UUID, une ligne |
| N | Non-régression PAY | PASS — droits PAY séparés |
| O | Suppression de son propre mouvement CARNET | PASS |
| P | Conservation du mouvement PAY fictif | PASS — 1 ligne conservée |

Les 16 résultats sont persistés dans `carnet02_lab.test_results`.

## 5. Réserve sécurité à ne pas masquer

Le contrôle Supabase signale les six tables du schéma `carnet02_lab` avec RLS désactivé. C'est un avertissement critique du linter.

**État observé en complément :** les privilèges de schéma ont été révoqués pour les rôles API ; les contrôles SQL donnent :
- `anon_schema_usage = false`
- `authenticated_schema_usage = false`
- `anon_table_select = false`
- `authenticated_table_select = false`

Le schéma n'est donc pas accessible aux rôles API contrôlés lors de cette recette. Cela ne remplace pas RLS. Ne pas ajouter le schéma aux schémas exposés de l'API. La correction RLS doit être décidée avant tout usage partagé ou exposition. Le SQL de base proposé par le linter est :

```sql
ALTER TABLE carnet02_lab.actors ENABLE ROW LEVEL SECURITY;
ALTER TABLE carnet02_lab.founders ENABLE ROW LEVEL SECURITY;
ALTER TABLE carnet02_lab.admissions ENABLE ROW LEVEL SECURITY;
ALTER TABLE carnet02_lab.pay_subscriptions ENABLE ROW LEVEL SECURITY;
ALTER TABLE carnet02_lab.movements ENABLE ROW LEVEL SECURITY;
ALTER TABLE carnet02_lab.test_results ENABLE ROW LEVEL SECURITY;
```

Ce SQL n'a pas été appliqué. L'activation de RLS sans politiques bloquerait les accès des rôles concernés ; les politiques doivent être conçues explicitement. Le schéma reste privé et sans privilèges API.

Autre avertissement projet : la protection Auth contre les mots de passe compromis est désactivée. Le compte Auth existant n'a pas été modifié.

## 6. Limites de cette preuve

Cette recette est un harnais SQL isolé, pas une migration du moteur DIGIY CORE :
- les fonctions prennent un UUID acteur explicite ; elles ne lisent pas `auth.uid()` ;
- aucune session JWT réelle ni aucun appel navigateur/PostgREST n'a été éprouvé ;
- aucune politique RLS d'adhérent n'a été validée ;
- aucune Edge Function ni aucun frontend n'a été raccordé ;
- aucune copie de données CORE n'a été faite ;
- le modèle de données est un candidat minimal et doit être comparé aux contrats réels de CORE avant toute migration.

## 7. Décision

**CANDIDAT DE CONTRAT RECEVABLE POUR CONTRE-EXPERTISE — PAS DE GO INDUSTRIEL.**

Suite proposée :
1. traiter explicitement l'avertissement RLS et confirmer que le schéma reste non exposé ;
2. porter le contrat sur un harnais Auth/JWT réel dans l'atelier ;
3. éprouver les politiques et les permissions avec rôles anon/authenticated/service_role ;
4. comparer les signatures et dépendances aux RPC réelles de CORE ;
5. produire un PV de contre-expertise avant toute demande de fusion.

CORE, VPS, frontend public et fonctions Edge industrielles restent inchangés.
