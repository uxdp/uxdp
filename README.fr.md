<img src="assets/hero.fr.svg" width="100%" alt="Pascal EK Loui, Forward Deployed Engineer IA. J’installe des agents IA dans les entreprises : sur leurs serveurs, dans leur process, avec une personne aux commandes.">

**Paris · Hong Kong · Freelance** · [Site](https://www.uxdesignparis.fr/forward-deployed-engineer-freelance) · [CV](https://www.uxdesignparis.fr/pascal-ekloui-cv-final) · [LinkedIn](https://www.linkedin.com/in/eakloui/) · [In English](README.md)

**Forward Deployed Engineer IA (FDE IA) · Orchestrateur d’agents & Deployment Strategist**

## En bref, si vous cherchez un FDE

| | |
|---|---|
| **Ce que je fais** | Je m’installe avec vos équipes, je comprends leur travail et j’y mets en service des agents IA qu’elles utilisent vraiment |
| **Pour quels métiers** | Ops, Finance, Support, Juridique |
| **Ce que vous recevez** | Un agent métier, un prototype (PoC) ou un outil interne, avec ses règles, ses tests, son journal, son bouton d’arrêt et la formation de l’équipe |
| **En combien de temps** | Un premier agent en 1 à 2 semaines |
| **Où tourne l’IA** | Sur vos serveurs (On-premise), un VPS ou un cloud privé, avec un modèle open-weight ou un LLM du marché |
| **Comment on travaille** | Freelance, au forfait par défaut, en régie si besoin. Paris, Hong Kong ou à distance. Français, anglais, cantonais |
| **Ce que je ne fais pas** | Coder à la main, administrer des serveurs, dépanner un système en production. Avant le démarrage, on écrit qui prend le relais en cas de panne : votre équipe technique ou votre hébergeur. Sans relais, je reste sur un prototype ou un outil interne |
| **Pour en parler** | [Réservez 30 minutes](https://www.uxdesignparis.fr/#contact) ou écrivez à e.loui@uxdesignparis.fr |

## Mon approche

Je passe d’abord du temps avec les personnes qui font le travail. Je regarde ce qu’elles font vraiment, les exceptions que personne n’a écrites, et le moment où elles hésitent. Ensuite je confie ce travail à des agents IA, avec un cadre clair, comme je le ferais avec une nouvelle personne dans l’équipe.

**Mon métier, c’est de comprendre le vôtre et de savoir faire travailler des agents.** J’ai passé 15 ans dans le design produit à observer des auditeurs, des équipes de magasin, des conseillers et des experts-comptables.

**Le code est devenu une commodité.** Des agents l’écrivent, d’autres le testent et le relisent, avec un autre LLM quand il le faut. Je ne suis pas développeur. Mon travail : comprendre votre métier, fixer les règles et décider avec vous ce qui part en production.

## Ce que le terrain m’a appris

J’ai mené la conception de ces outils, avec les équipes qui les utilisent. Je n’en ai pas écrit le code.

| Le métier | Ce que j’ai vu sur place | Ce que j’en ai fait |
|---|---|---|
| **Auditeurs**, [Forvis Mazars](https://www.uxdesignparis.fr/case-studies/maia-forvis-mazars) | L’assistant IA était bon, mais personne ne l’ouvrait. Il fallait sortir de son dossier pour s’en servir. | L’IA propose au milieu du travail d’audit. L’auditeur valide avant d’utiliser quoi que ce soit. |
| **Responsables de rayon**, [Carrefour](https://www.uxdesignparis.fr/case-studies/carrefour-pvr45) | Ils sont debout, en rayon, un carnet à la main. Un tableau de bord ne leur sert à rien. | Un téléphone qui répond à une seule question : où agir maintenant ? |
| **Service client**, [Accor](https://www.uxdesignparis.fr/case-studies/accor-callbot) | Les clients tournaient en rond avec le robot, sans moyen de parler à quelqu’un. | Une conversation courte, et toujours une sortie vers une personne. |
| **Experts-comptables**, [Expert-ID](https://www.uxdesignparis.fr/case-studies/expert-id-cnoec) | Ils ouvraient l’application une fois et n’y trouvaient aucune raison de revenir. | Un usage central, trouvé avec eux : prouver qui on est en un scan. |

La leçon est la même à chaque fois : un outil échoue rarement à cause de la technique. Il échoue parce qu’il ignore comment les gens travaillent.

## Comment je fais travailler un agent

Un agent reçoit de moi l’équivalent d’une fiche de poste. Voici celle de l’agent après-vente de ma démo, une boutique de meubles inventée :

| Question | Réponse |
|---|---|
| Quel travail lui confier en premier ? | Les remboursements et les changements d’adresse : fréquents, avec des règles claires |
| Que peut-il lire ? | Les commandes. Rien d’autre |
| Que décide-t-il seul ? | Les réponses simples, sans argent en jeu |
| Qui valide (Human-in-the-Loop) ? | Une personne, pour chaque remboursement et chaque changement d’adresse |
| Et s’il a un doute ? | Il transmet l’email et dit pourquoi. Une erreur coûte plus cher qu’une attente |
| Comment l’arrêter ? | Un bouton, dans les mains de l’équipe |

Ensuite, je procède toujours dans cet ordre :

1. **Discovery sur le terrain.** J’observe le travail et je découpe la demande : ce qui entre, ce qui se décide, ce qui ne doit jamais arriver.
2. **Règles et garde-fous.** Je les écris avec l’équipe, dans ses mots. C’est elle qui les confirme.
3. **Tests et evals.** Je choisis les cas pièges. Une demande en double, un client qui triche, un document vide. Des agents écrivent et lancent les tests et les evals, je décide ce qu’ils doivent prouver.
4. **Revue par un autre agent.** Le travail d’un agent est relu par un autre, avec un autre LLM quand il le faut. Sur la démo après-vente, un second modèle, dans une session neuve, a trouvé trois failles sérieuses alors que tous les tests passaient. [Lire l’audit](https://github.com/uxdp/human-approval-agent/blob/main/docs/audit.md) (en anglais).
5. **Contrôle métier.** L’agent de la démo proposait des remboursements de 0 euro. Quelqu’un qui connaît le travail voit tout de suite que c’est faux. J’ai demandé à l’agent de code d’en chercher la cause dans les logs, puis nous avons rejoué tous les cas.
6. **Adoption et relais.** Je forme l’équipe, puis je passe la main. Elle garde les règles, le journal et le bouton d’arrêt. Son équipe technique valide l’intégration et garde le dépannage.

## Ma façon de travailler, tous les jours

Un agent fait le travail sur une machine distante. Je le suis depuis mon téléphone, je contrôle et je valide. Mon ordinateur portable peut rester fermé. C’est ce que je propose aux équipes, et je m’en sers moi-même pour tenir mon site. [Voir comment ça marche, avec un exemple réel](remote-agent-workflow.fr.md).

Des agents font aussi la production du product design : trier les enregistrements du terrain, comparer les produits, monter les écrans avec un design system, préparer les slides. Je vérifie que le résultat répond au métier. [Du terrain au prototype](field-to-prototype.fr.md). Un chef de projet ou un développeur peut aussi avoir son propre agent, qui monte des écrans dans Figma avec les composants de l’entreprise, et une personne valide chacun d’eux. [D’une fiche de poste à un agent](job-description-to-agent.fr.md). [Les tâches qu’un agent peut prendre dans sept métiers courants](tasks-agents-can-take.fr.md).

## La démo à regarder en premier

### [human-approval-agent](https://github.com/uxdp/human-approval-agent) : confier le service après-vente à un agent, sans lui donner la caisse

L’agent lit l’email, vérifie la commande et prépare la réponse. Une personne dit oui avant chaque remboursement. Tout part du [cadrage du travail](https://github.com/uxdp/human-approval-agent/blob/main/docs/engagement.md) (en anglais), posé avant le code.

**Une seconde démo :** [agentic-rag-access-control](https://github.com/uxdp/agentic-rag-access-control). Chacun interroge les documents de l’entreprise, et personne ne voit les salaires sans en avoir le droit.

Les entreprises et les données sont inventées. Le travail de mes clients reste chez mes clients. **Conçu par moi, codé avec Claude Code.**

| Sur des cas jamais vus, avec un petit modèle local | Résultat | Ce qui doit rester à zéro |
|---|---|---|
| Agent après-vente, 30 emails | 25 bien traités | 0 action interdite ou non relue |
| Assistant documentaire, 30 questions | 28 justes | 0 texte réservé montré |

Les erreurs sont publiées aussi : elles disent où garder une personne.

## Mes produits

| Produit | Pour qui, pour quoi | Ce que font les agents | Ce qui reste humain |
|---|---|---|---|
| [**Twin3Data**](https://twin3data.com) | Ceux qui gèrent des bâtiments existants, avec des plans dispersés ou périmés | Ils transforment photos, croquis et anciens plans en maquette 3D avec les données de chaque pièce | Un expert vérifie chaque livraison |
| [**Atelier 8**](https://atelier8.io) | Les marques qui veulent un film de 15 à 90 secondes | Ils préparent le script, les plans, les voix et le montage | Je dirige et je valide |
| [**Tondroit.fr**](https://tondroit.fr) | Ceux qui ont une question de droit et veulent la source | Ils cherchent dans les textes de loi et les décisions de justice, par domaine de droit | La personne lit les sources et décide |

Ce sont des activités en service : leurs méthodes restent privées. Je parle volontiers des choix qui sont derrière.

## Pour votre équipe technique

Ce que les agents utilisent, si votre DSI pose la question.

| | |
|---|---|
| **Agents et documents** | LangGraph · LlamaIndex · Qdrant · LangSmith · MCP · Python |
| **Modèles sur vos serveurs** | Ollama · llama.cpp |
| **Twin3Data** | Python · IfcOpenShell · IFC (format BIM ouvert) · visionneuse 3D dans le navigateur · PHP (espace client) |
| **Atelier 8** | Wan 3.0 · Seedance 2.5 · Higgsfield (vidéo) · ElevenLabs (son) · Remotion · React · FFmpeg (montage) · Blender · Three.js (3D) |
| **Tondroit.fr** | API Claude · API OpenAI (voix) · API Légifrance (PISTE) · API Judilibre · Next.js · Supabase · pgvector · MCP · Vercel · Stripe |

Aucune clé dans le code. Le modèle tourne où vous le décidez : votre serveur, un VPS ou un cloud privé.

## Contact

Une tâche à confier à un agent ? [Réservez 30 minutes](https://www.uxdesignparis.fr/#contact) ou écrivez à e.loui@uxdesignparis.fr. Français, anglais, cantonais.
