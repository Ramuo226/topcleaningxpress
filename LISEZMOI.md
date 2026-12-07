# Site Top Cleaning Xpress LLC

## 1. Remplacer les infos (dans index.html)

Déjà intégrés : logo, couleurs rose/vert, téléphone (404) 400-9011, e-mail mmusa@topcleaningxpress.com, Myriam Moussa (Owner).

Il reste à chercher et remplacer :

| À chercher | Remplacer par | Exemple |
|---|---|---|
| `[HOURS]` | horaires | Mon–Sat, 8am–6pm |
| `YOUR_FORM_ID` | identifiant Formspree (étape 2) | xyzabcd |

À vérifier aussi :
- « Licensed & insured » : à garder seulement si c'est vrai.
- Les quartiers (Atlanta, Decatur…) : à ajuster selon vos zones.
- Le domaine : le site utilise topcleaningxpressllc.com (balises `canonical`, `og:`, `sitemap.xml`, `robots.txt`). Si le domaine final est topcleaningxpress.com, remplacez-le partout.
- Les avis : remplacer `[Add 2–3 real customer reviews here]` par de vrais avis.

## 2. Faire marcher le formulaire (gratuit)

1. Créez un compte sur formspree.io.
2. Créez un formulaire, avec votre e-mail comme destinataire.
3. Copiez l'identifiant (la fin de l'adresse `https://formspree.io/f/xxxxxx`) et mettez-le à la place de `YOUR_FORM_ID`.

## 3. Mettre en ligne sur Vercel

1. Créez un compte sur vercel.com (le plan Pro est requis pour un site d'entreprise).
2. Mettez ce dossier sur GitHub, puis dans Vercel : « Add New… › Project » et importez le dépôt. Pas de réglage : c'est un site statique.
   (Ou, en ligne de commande, dans ce dossier : `npx vercel` puis `npx vercel --prod`.)
3. Dans le projet : Settings › Domains › ajoutez `topcleaningxpressllc.com` et `www.topcleaningxpressllc.com`.
4. Vercel affiche les enregistrements DNS à créer : ajoutez-les chez votre registraire (là où vous avez acheté le domaine). Le site apparaît en général en quelques minutes à quelques heures.
