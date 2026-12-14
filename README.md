# NOTNOTE

Portail scolaire NOTNOTE, application web statique en HTML, CSS et JavaScript.

## Déploiement sur Netlify

1. Relier ce dépôt GitHub au projet Netlify.
2. Choisir `main` comme branche de production.
3. Laisser la commande de build vide.
4. Utiliser `.` comme répertoire de publication.

L'application utilise Supabase pour l'authentification et les données. Le fichier `index.html` contient une URL de projet et une clé publishable destinée au navigateur. Ne jamais placer une clé `service_role` ou un secret dans le code public.

Les codes démo sont fictifs et ne constituent pas un mécanisme de sécurité.
