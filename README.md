# PolyBuzz Requests

Site public de dépôt de demandes de bots PolyBuzz, avec deux formulaires :
- Personnage existant (canon / AU)
- OC (personnage original)

Les demandes sont enregistrées dans la table Supabase `public.bot_requests`. La politique RLS autorise uniquement l'insertion publique ; aucune lecture publique n'est accordée.

## Publication
Le workflow GitHub Actions publie automatiquement le contenu du dépôt sur GitHub Pages à chaque push sur `main`.

Dans GitHub : Settings → Pages → Build and deployment → Source : **GitHub Actions**.

## Configuration Supabase
Le site utilise l'URL et la clé publishable du projet Supabase configuré dans `index.html`. La clé publishable est destinée à être publique ; la sécurité repose sur RLS. Ne jamais placer de clé `service_role` dans le site.
