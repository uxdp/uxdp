# D’une fiche de poste à un agent : des écrans sans attendre un designer

[English version](job-description-to-agent.md)

Un chef de projet a besoin d’un écran pour jeudi. Un développeur a besoin d’un formulaire qui ressemble au reste du produit. Il n’y a pas de designer, ou le seul de l’équipe est pris pour trois semaines.

Je peux mettre en place un agent pour ça. Ils décrivent leur besoin, et l’agent monte l’écran dans Figma avec les composants que l’entreprise utilise déjà.

**Les règles viennent de quelqu’un qui a fait ce métier pendant 15 ans. L’agent fait les écrans. Le jugement reste à l’UX.**

C’est une offre et une méthode, pas un cas client.

## Je pars de la fiche de poste

Une fiche de poste mélange des tâches et du jugement. Je la lis ligne par ligne avec l’équipe, et on trie. Pour un product designer, cela donne souvent ceci :

| Dans la fiche de poste | Qui s’en charge | Pourquoi |
|---|---|---|
| Monter les écrans dans Figma avec le design system | **Agent** | Les pièces et les règles existent déjà |
| Préparer les variantes : vide, erreur, chargement, mobile | **Agent** | Répétitif, et souvent oublié |
| Relier les écrans en prototype cliquable | **Agent** | Vite fait, vite jeté |
| Regarder comment font d’autres produits | **Agent, puis une personne** | L’agent collecte, quelqu’un choisit |
| Contrôler la cohérence et l’accessibilité | **Agent, puis une personne** | L’agent trouve beaucoup de problèmes, pas tous |
| Ajouter ou changer un composant du design system | **Personne** | Cela touche tous les produits |
| Rencontrer les utilisateurs et comprendre leur travail | **Personne** | Il faut être sur place |
| Décider quoi construire et quoi abandonner | **Personne** | Quelqu’un doit en répondre |

Le même tri marche pour d’autres métiers. Seules les lignes changent. [Voici la liste pour sept métiers courants](tasks-agents-can-take.fr.md).

## Comment un chef de projet ou un développeur s’en sert

1. **Il décrit le besoin.** Qui utilise l’écran, pour faire quoi, et ce qui peut mal tourner. S’il manque une information, l’agent la demande.
2. **L’agent monte l’écran.** Dans un fichier brouillon Figma, avec vos composants, vos couleurs et vos espacements.
3. **Il dit ce qu’il ne savait pas.** Composant manquant, règle floue, cas non prévu : il en fait la liste au lieu de deviner.
4. **On l’essaie.** On clique dedans avec quelqu’un qui fait le métier.
5. **Une personne valide.** Rien ne va dans le fichier officiel ni en développement avant ça.

## Les limites que je fixe

- Il travaille sur des brouillons. Il ne change jamais le design system.
- Il utilise les composants existants. S’il en manque un, il s’arrête et le dit.
- Il n’ouvre que les fichiers qu’on lui donne.
- Chaque écran porte le nom de la personne qui l’a demandé et de celle qui l’a validé.

## Quand il faut quand même un designer

- Le produit est nouveau et il n’y a pas encore de design system.
- Le problème n’est pas clair, et un écran ne ferait que le cacher.
- Le parcours est sensible : paiement, santé, ou décision sur une personne.
- Les utilisateurs sont perdus et personne ne sait pourquoi.

Si vous avez un designer, l’agent le décharge des écrans répétitifs, et c’est lui qui fixe les règles. Si vous n’en avez pas, j’apporte ce jugement au départ : je pose les premières règles avec vous, et je vous dis quand appeler un designer.

## Ce qu’il faut avant de commencer

- Un design system, même petit, avec des composants nommés. S’il n’existe pas, on commence par là.
- Un abonnement Figma qui permet à un agent de modifier des fichiers. [Figma donne les conditions](https://developers.figma.com/docs/figma-mcp-server/write-to-canvas) et précise que le résultat peut demander une relecture et des retouches.
- Cinq à dix écrans passés dont vous êtes contents, pour comparer le travail de l’agent.

À voir aussi : [du terrain au prototype](field-to-prototype.fr.md), pour le travail qui vient avant les écrans.
