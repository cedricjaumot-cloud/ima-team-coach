# IMA — Audit Assur

Applications internes de suivi et gestion des actions.

## Structure

```
/                   → Tableau de bord (page d'accueil)
/follow/            → Suivi Retours
/todo/              → To Do Board
```

## Branches

| Branche | Environnement | URL |
|---------|--------------|-----|
| `main`  | Production   | ima.auditassur.be |
| `stable`| Dernière version stable | via GitHub Pages |
| `dev`   | Tests en cours | via GitHub Pages |

## Déploiement

GitHub Pages est activé sur la branche `main`.
Tout `git push` sur `main` met à jour la production automatiquement.

## Workflow

1. Travailler sur `dev`
2. Tester sur l'URL de la branche `dev`
3. Si OK → merger `dev` dans `main`
4. Mettre à jour `stable` en copiant `main`

## Backend

Supabase — base PostgreSQL hébergée.
- Table `actions` → To Do Board
- Table `suivis` → Suivi Retours
