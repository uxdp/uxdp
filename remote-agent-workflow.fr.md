# Le travail avance, et personne n’a besoin de rester devant l’écran

[English version](remote-agent-workflow.md)

Je n’installe pas de l’IA pour suivre la mode. J’installe ce qui sert vraiment. Moi, cette façon de travailler me fait gagner énormément de temps, et je ne suis plus obligé de rester devant mon PC.

Beaucoup de métiers obligent encore à rester à son poste : ouvrir le dossier, vérifier, saisir, envoyer, recommencer.

Je mets en place des agents qui font ce travail sur une machine distante. La personne les suit depuis son téléphone, répond quand il faut décider, et peut les arrêter à tout moment. L’ordinateur du bureau peut être éteint.

**La personne ne disparaît pas. Elle passe de l’exécution à la décision.**

| Avant | Avec un agent suivi à distance |
|---|---|
| Quelqu’un reste à son poste pour faire la tâche | L’agent la fait, sur une machine distante |
| Le travail s’arrête quand il part | Il continue jusqu’à la prochaine décision |
| Il contrôle à la fin | Il voit les étapes et valide celles qui comptent |
| On demande à un collègue où il en est | On ouvre son téléphone et on regarde |

Par exemple, un agent peut trier les demandes du support, préparer des devis ou relancer les pièces manquantes. Rien n’est envoyé, payé ni supprimé sans le oui de la personne.

## Une demande courante : collecter, croiser, rendre compte

Vous envoyez un message depuis votre téléphone : « Regarde ces cinq sites de fournisseurs, compare avec notre fichier de prix et dis-moi ce qui a changé. »

1. **Il collecte.** L’agent ouvre les sites et les fichiers que vous autorisez, et lit les données.
2. **Il croise.** Il réunit tout dans un seul tableau et signale les écarts et les contradictions.
3. **Il rend compte.** Vous recevez un fichier Excel et une synthèse d’une page.
4. **Vous contrôlez.** Chaque chiffre garde sa source, vous pouvez l’ouvrir et vérifier.

Il ne va que là où il a le droit d’aller : les accès que vous lui donnez et les conditions de chaque site. Quand un chiffre manque, il le dit au lieu de deviner.

## La preuve : mon propre site

Je travaille comme ça tous les jours. Je demande un changement avec mes mots. Un agent modifie [uxdesignparis.fr](https://www.uxdesignparis.fr), le teste, le publie et vérifie le résultat en ligne. Je suis et je valide depuis mon téléphone ou n’importe quel ordinateur, mon portable fermé.

C’est mon propre site, pas un projet client. Je n’ai pas créé l’agent : c’est Claude Code. Ma part, c’est le cadre autour : les règles, les accès, les contrôles et les validations.

## La boucle

```mermaid
flowchart TD
  A["Je demande, avec mes mots"] --> B["L’agent lit les règles et modifie"]
  B --> C["Il teste en taille mobile et ordinateur"]
  C --> D{"Une proposition, ou un changement que j’ai demandé ?"}
  D -->|Proposition| E["Je vois un aperçu et je décide"]
  E -->|Oui| F["Il publie"]
  E -->|Non| B
  D -->|Demandé| F
  F --> G["Il vérifie le site en ligne"]
  G --> H["Je regarde aussi"]
  H -->|Quelque chose ne va pas| A
```

## Où tournent les choses

| Élément | Rôle |
|---|---|
| **La conversation** | Là où je demande, vois les aperçus et valide, depuis n’importe quel appareil |
| **L’agent** | Travaille dans un espace cloud séparé, donc mon portable peut rester fermé |
| **Un PC Windows distant (VPS)** | Garde mon navigateur et mes autres outils IA. L’agent utilise ce navigateur quand une tâche en a besoin. Je l’ouvre avec Windows App |
| **GitHub** | Enregistre chaque changement du site et permet de revenir en arrière |
| **Vercel** | Met en ligne chaque changement publié |

## Ce que l’agent peut faire

| Action | Qui décide |
|---|---|
| Faire un changement que j’ai demandé | L’agent, puis il me le dit |
| Publier ce qu’il propose | Moi, après un aperçu |
| Supprimer définitivement, ou écrire à quelqu’un | Moi, à chaque fois |
| Taper un mot de passe | Moi seul. L’agent ne le fait jamais |

Les règles, mes choix passés et les mots que je n’emploie jamais sont écrits. L’agent les lit au début de chaque session.

## Une vraie demande, du début à la fin

24 décembre 2026, heures UTC. La section « Mon métier » de l’accueil était difficile à comprendre.

| Heure | Ce qui s’est passé |
|---|---|
| 07:20 | Je demande une nouvelle version : expliquer ma façon de travailler, garder la même animation |
| 07:31 | Un aperçu est prêt, en cinq étapes |
| 07:32 | Je dis oui. La section part en ligne |
| 07:40 | Sur mobile, je vois que le texte cache l’animation. Les tests de l’agent ne l’avaient pas vu |
| 07:42 | La correction est enregistrée, puis part en ligne |

Les deux dernières lignes comptent le plus. Les tests passaient et la page était quand même fausse. C’est pour cela qu’une personne reste dans la boucle.

## Ce que je changerais chez un client

Ici, « demande-moi avant de publier » est une règle écrite. L’agent la suit, mais rien de technique ne l’empêche de publier. Pour mon propre site, je l’accepte : une erreur s’annule vite.

Chez un client, je demanderais un vrai verrou :

- l’agent propose et ne peut pas publier seul ;
- une personne désignée valide dans GitHub avant toute mise en ligne ;
- ses accès se limitent au seul projet sur lequel il travaille ;
- l’équipe technique du client garde les clés et peut l’arrêter à tout moment.

Le client choisit aussi le modèle et l’endroit où il tourne.

Le code du site et mes règles complètes restent privés. Pour voir une démo où la validation est inscrite dans le code : [human-approval-agent](https://github.com/uxdp/human-approval-agent).

**Conçu par moi, codé avec Claude Code.**
