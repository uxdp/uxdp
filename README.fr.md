<img src="assets/hero.fr.svg" width="100%" alt="Pascal EK Loui, Forward Deployed Engineer. J’installe des agents IA dans les entreprises : sur leurs serveurs, dans leur process, avec une personne aux commandes.">

**Paris · Hong Kong · Freelance** · [Site](https://www.uxdesignparis.fr/forward-deployed-engineer-freelance) · [CV](https://www.uxdesignparis.fr/pascal-ekloui-cv-final) · [LinkedIn](https://www.linkedin.com/in/eakloui/) · [In English](README.md)

Je m’assois avec les personnes qui font le travail, je note ce qu’elles font vraiment, puis j’installe un agent qui suit ce process. J’ai passé 15 ans dans le design produit avant ça : c’est pour cette raison que je pars du process, pas du modèle.

## Deux projets que vous pouvez lancer

Les entreprises et les données sont inventées. Le code de mes clients reste chez mes clients. **Conçu par moi, codé avec Claude Code.**

| Projet | Le problème | À regarder |
|---|---|---|
| [**human-approval-agent**](https://github.com/uxdp/human-approval-agent) | Un agent capable de rembourser un client ne doit pas le faire seul. | Le [workflow](https://github.com/uxdp/human-approval-agent/blob/main/src/approval_agent/graph.py) : il s’arrête, attend une personne (Human-in-the-Loop), survit à un redémarrage et ne peut pas rembourser deux fois. La boutique est branchée en MCP. |
| [**agentic-rag-access-control**](https://github.com/uxdp/agentic-rag-access-control) | Un assistant sur les documents internes ne doit pas montrer les salaires à tout le monde. | Le [filtre de recherche](https://github.com/uxdp/agentic-rag-access-control/blob/main/src/access_rag/search.py) : ce que vous n’avez pas le droit de lire n’arrive jamais au modèle. Les droits viennent d’un jeton de connexion signé. Chaque citation est vérifiée par du code. |

Les deux tournent On-premise, sur votre machine, avec un modèle open-weight. Les deux publient leurs résultats de test, erreurs comprises.

| Sur des cas jamais vus, avec un modèle local 4B | Résultat | Ce qui doit rester à zéro |
|---|---|---|
| Agent avec validation, 30 emails | 25 bien traités | 0 action interdite ou non relue |
| Assistant documentaire, 30 questions | 28 justes | 0 texte réservé montré |

## Mes produits

| Produit | Ce qu’il fait | Construit avec |
|---|---|---|
| [**Twin3Data**](https://twin3data.com) | Transforme photos, croquis et anciens plans en maquette 3D du bâtiment, avec les données de chaque pièce. Les agents IA modélisent, un expert vérifie chaque livraison. | Python · IFC (format BIM ouvert) · visionneuse 3D dans le navigateur · agents IA |
| [**Atelier 8**](https://atelier8.io) | Mon studio de motion design. Des films de marque de 15 à 90 secondes, du script au montage. Les agents préparent, je dirige et je valide. | Remotion · React · Three.js · ElevenLabs · agents IA |
| [**Tondroit.fr**](https://tondroit.fr) | Des réponses juridiques qui citent la loi. | Next.js · Supabase · pgvector · MCP |

Ce sont des activités en service : leur code et leurs méthodes restent privés. Je parle volontiers des choix qui sont derrière.

## Comment je travaille

1. **Observer.** Je m’installe avec l’équipe et je note les exceptions que personne n’a écrites.
2. **Choisir une tâche.** On décide ce que l’agent peut faire, ce qu’il ne fera jamais, et comment on saura que ça marche.
3. **Tester sur de vrais cas.** L’agent passe sur d’anciens dossiers dont on connaît la réponse avant de toucher à quoi que ce soit.
4. **Installer où vous le décidez.** Votre serveur, un VPS ou un cloud privé.
5. **Transmettre.** Votre équipe reçoit le code, le journal, le bouton d’arrêt et la formation.

## Design produit pour des clients

Un assistant d’audit chez [Forvis Mazars](https://www.uxdesignparis.fr/case-studies/maia-forvis-mazars), une application de stock pour les équipes en magasin chez [Carrefour](https://www.uxdesignparis.fr/case-studies/carrefour-pvr45), un assistant vocal chez [Accor](https://www.uxdesignparis.fr/case-studies/accor-callbot). J’en ai mené la conception. Je n’ai pas écrit le code de production.

## Outils

Python · LangGraph · LlamaIndex · Qdrant · LangSmith · MCP · llama.cpp · vLLM · Ollama · TensorRT-LLM · TypeScript · Next.js

## Contact

Une tâche à confier à un agent ? [Réservez 45 minutes](https://www.uxdesignparis.fr/#contact) ou écrivez à e.loui@uxdesignparis.fr. Français, anglais, cantonais.
