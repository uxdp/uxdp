<img src="assets/hero.fr.svg" width="100%" alt="Pascal EK Loui, Forward Deployed Engineer IA. J’installe des agents IA dans les entreprises : sur leurs serveurs, dans leur process, avec une personne aux commandes.">

**Paris · Hong Kong · Freelance** · [Site](https://www.uxdesignparis.fr/forward-deployed-engineer-freelance) · [CV](https://www.uxdesignparis.fr/pascal-ekloui-cv-final) · [LinkedIn](https://www.linkedin.com/in/eakloui/) · [In English](README.md)

**Forward Deployed Engineer IA (FDE IA) · Orchestrateur d’agents & Deployment Strategist**

Je m’assois avec les personnes qui font le travail, je note ce qu’elles font vraiment, puis j’installe un agent qui suit ce process. J’ai passé 15 ans dans le design produit avant ça : c’est pour cette raison que je pars du process, pas du modèle.

Je n’écris pas le code à la main. Claude Code et Codex l’écrivent. Moi, je décide quoi construire, je choisis l’architecture, je teste, je fais auditer et je fais adopter l’outil. **Je suis architecte de solutions IA et traducteur métier, pas ingénieur logiciel d’infrastructure.**

## Les missions que je prends

- **Des agents métier et des automatisations** pour les équipes Ops, Finance, Support et Juridique.
- **Des prototypes fonctionnels (PoC) et des produits IA**, avec une première version à tester en quelques jours.
- **Des outils internes** que les équipes adoptent sans friction.

L’infrastructure lourde, les plateformes de données et l’optimisation de bases de données ne sont pas mon métier. Votre équipe technique ou votre hébergeur le fera mieux que moi.

## Deux projets que vous pouvez lancer

Les entreprises et les données sont inventées. Le code de mes clients reste chez mes clients. **Conçu par moi, codé avec Claude Code.**

| Projet | Le problème | À regarder |
|---|---|---|
| [**human-approval-agent**](https://github.com/uxdp/human-approval-agent) | Un agent capable de rembourser un client ne doit pas le faire seul. | Le [workflow](https://github.com/uxdp/human-approval-agent/blob/main/src/approval_agent/graph.py) : il s’arrête, attend une personne (Human-in-the-Loop), survit à un redémarrage et ne peut pas rembourser deux fois. La boutique est branchée en MCP. |
| [**agentic-rag-access-control**](https://github.com/uxdp/agentic-rag-access-control) | Un assistant sur les documents internes ne doit pas montrer les salaires à tout le monde. | Le [filtre de recherche](https://github.com/uxdp/agentic-rag-access-control/blob/main/src/access_rag/search.py) : ce que vous n’avez pas le droit de lire n’arrive jamais au modèle. Les droits viennent d’un jeton de connexion signé. Chaque citation est vérifiée par du code. |

Les deux tournent On-premise, sur votre machine, avec un modèle open-weight. Les deux expliquent leur architecture en cinq étapes simples, disent ce qui se passe en cas de panne et publient leurs résultats de test, erreurs comprises.

| Sur des cas jamais vus, avec un modèle local 4B | Résultat | Ce qui doit rester à zéro |
|---|---|---|
| Agent avec validation, 30 emails | 25 bien traités | 0 action interdite ou non relue |
| Assistant documentaire, 30 questions | 28 justes | 0 texte réservé montré |

## Mes produits

| Produit | Ce qu’il fait | Construit avec |
|---|---|---|
| [**Twin3Data**](https://twin3data.com) | Transforme photos, croquis et anciens plans en maquette 3D du bâtiment, avec les données de chaque pièce. Les agents IA modélisent, un expert vérifie chaque livraison. | Python · IfcOpenShell · IFC (format BIM ouvert) · visionneuse 3D dans le navigateur · agents IA |
| [**Atelier 8**](https://atelier8.io) | Mon studio de motion design. Des films de marque de 15 à 90 secondes, du script au montage. Les agents préparent, je dirige et je valide. | **Vidéo IA :** Wan 3.0 · Seedance 2.5 · Higgsfield<br>**Son :** ElevenLabs<br>**Montage :** Remotion · React · FFmpeg<br>**3D :** Blender · Three.js |
| [**Tondroit.fr**](https://tondroit.fr) | Des réponses juridiques qui citent la loi. La question peut être dictée. | **IA :** API Claude · API OpenAI (voix)<br>**Sources officielles :** API Légifrance (PISTE) · API Judilibre<br>**Application :** Next.js · Supabase · pgvector · MCP · Vercel · Stripe |

**Le chemin suivi, en une ligne chacun :**

- **Twin3Data :** plans et photos → les agents modélisent → un expert vérifie → la maquette IFC et ses données s’ouvrent dans l’espace client.
- **Atelier 8 :** script → voix et musique → plans générés par IA ou scènes 3D → montage → je contrôle avant l’envoi.
- **Tondroit.fr :** question écrite ou dictée → l’agent du bon domaine de droit → textes de loi et décisions de justice → réponse avec ses sources.

Ce sont des activités en service : leur code et leurs méthodes restent privés. Je parle volontiers des choix qui sont derrière.

## Comment je travaille

1. **Je découpe le besoin.** Une demande floue devient une courte liste : ce qui entre, ce que l’agent décide, ce qu’il ne fera jamais, et comment on saura que ça marche. Je m’installe avec l’équipe pour trouver les exceptions que personne n’a écrites.
2. **Je choisis les cas limites avant de faire confiance au code.** Un fichier vide, un fichier abîmé, une API qui ne répond pas, quelqu’un qui demande deux fois, quelqu’un qui essaie de tricher. L’agent de code écrit les tests et les lance. Moi, je décide ce qu’ils doivent prouver. [Les voir](https://github.com/uxdp/human-approval-agent/blob/main/tests/test_edge_cases.py).
3. **Je fais auditer le code par une autre IA.** Un autre modèle, dans une session neuve, avec pour consigne d’être un ingénieur sécurité très strict : failles, clés exposées, boucles infinies. Sur l’agent avec validation, il a trouvé trois failles sérieuses alors que tous les tests passaient. [Lire l’audit](https://github.com/uxdp/human-approval-agent/blob/main/docs/audit.md) (en anglais).
4. **Je lis les logs jusqu’à la cause.** Ma première version proposait des remboursements de 0 euro. La règle les bloquait, mais la cause était ailleurs : le serveur local ne montrait pas au modèle le sens de chaque champ. J’ai corrigé la cause, pas le symptôme.
5. **Je protège les clés et les données.** Aucune clé dans le code. Le modèle tourne où vous le décidez : votre serveur, un VPS ou un cloud privé. Ce qu’une personne n’a pas le droit de lire n’arrive jamais au modèle.
6. **Je passe le relais.** Votre équipe reçoit le code, les tests, le journal, le bouton d’arrêt et la formation. Pour des volumes critiques, vos développeurs relisent le travail et valident l’intégration finale.

## Design produit pour des clients

Un assistant d’audit chez [Forvis Mazars](https://www.uxdesignparis.fr/case-studies/maia-forvis-mazars), une application de stock pour les équipes en magasin chez [Carrefour](https://www.uxdesignparis.fr/case-studies/carrefour-pvr45), un assistant vocal chez [Accor](https://www.uxdesignparis.fr/case-studies/accor-callbot). J’en ai mené la conception. Je n’ai pas écrit le code de production.

## Outils

Python · LangGraph · LlamaIndex · Qdrant · LangSmith · MCP · llama.cpp · vLLM · Ollama · TensorRT-LLM · TypeScript · Next.js

## Contact

Une tâche à confier à un agent ? [Réservez 30 minutes](https://www.uxdesignparis.fr/#contact) ou écrivez à e.loui@uxdesignparis.fr. Français, anglais, cantonais.
