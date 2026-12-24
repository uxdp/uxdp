# Du terrain au prototype, avec des agents

[English version](field-to-prototype.md)

Pendant 15 ans, j’ai fait du product design à la main : écouter les enregistrements, trier les notes, comparer les produits, dessiner les écrans, monter la présentation. Des agents peuvent maintenant faire l’essentiel de cette production.

**Ce qui reste à moi, c’est la partie qui décide si l’outil sera utilisé : comprendre le métier, choisir le problème, et vérifier que l’écran aide vraiment.**

Aujourd’hui, en tant que Forward Deployed Engineer IA, je l’apporte aux équipes produit au début d’un projet : elles ont quelque chose de cliquable avant que quiconque paie un développement complet.

## La chaîne

```mermaid
flowchart TD
  A["Je rencontre les gens qui font le travail"] --> B["Agent : transcrit et trie les enregistrements"]
  B --> C["Je vérifie les citations et je choisis le problème"]
  C --> D["Agent : compare les produits existants"]
  D --> E["Agent : monte les écrans avec le design system"]
  E --> F["Je vérifie que ça répond au métier"]
  F -->|Pas encore| E
  F -->|Oui| G["L’équipe l’essaie"]
  G --> H["Agent : prépare la synthèse et les slides"]
```

## Qui fait quoi

| Étape | Ce que fait l’agent | Ce que je fais |
|---|---|---|
| **Retours du terrain** | Transcrit l’audio, regroupe ce qui revient souvent, garde la citation exacte et l’endroit où elle a été dite | Je mène les entretiens, puis je compare les citations à l’enregistrement |
| **Benchmark** | Regarde comment d’autres produits règlent le même problème, avec liens et captures | Je choisis ce qui mérite d’être gardé. On s’inspire, on ne copie pas |
| **Écrans** | Prend les composants du design system et monte l’écran de façon autonome | Je vérifie les règles du métier, les exceptions, et ce qui se passe quand quelque chose tourne mal |
| **Prototype** | Relie les écrans pour obtenir quelque chose de cliquable | Je le mets devant de vrais utilisateurs et j’observe |
| **Rapport** | Réunit les insights clés dans un PowerPoint, chacun relié à sa source | Je décide de ce qu’on recommande, et je le présente |

## Pourquoi le design system vient d’abord

Sans lui, un agent invente un nouveau bouton à chaque écran. Avec lui, il travaille avec les mêmes pièces que votre équipe : les mêmes composants, les mêmes noms, les mêmes règles.

S’il manque un composant, l’agent le signale. Il n’en invente pas un. Quelqu’un de l’équipe décide.

## Ce qu’un agent rate

- **Un écran propre peut rester le mauvais écran.** Il a l’air fini, et il oublie l’exception qui arrive tous les jours.
- **Une synthèse peut lisser.** La personne en désaccord avec toutes les autres est parfois celle qui a raison. C’est pour cela que chaque insight garde sa citation.
- **Il n’était pas dans la pièce.** Il n’a pas vu la personne hésiter, ni ouvrir un carnet papier parce que l’outil était trop lent.

## Avec des enregistrements de vraies personnes

Les personnes donnent leur accord avant d’être enregistrées. Les noms sont retirés avant l’analyse. Quand les enregistrements ne doivent pas sortir de l’entreprise, le travail peut tourner sur un modèle local.

## Ce que l’équipe garde

Les retours triés avec leurs sources, le benchmark, le prototype, les slides, et les consignes données aux agents, pour que l’équipe puisse recommencer sans moi.

À voir aussi : [comment je suis un agent depuis mon téléphone](remote-agent-workflow.fr.md).
