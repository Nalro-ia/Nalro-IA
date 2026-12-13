# Orlan · Nalro-ia

**Technicien datacenter chez OVHcloud depuis 2016. Développeur d'applications de bureau en autodidacte depuis 2026.**

Je déploie de l'infrastructure IT le jour. Le soir, je construis des logiciels Windows locaux, respectueux des données, avec de l'IA quand elle est utile. En six mois, je suis passé de zéro ligne de code à deux applications publiées, dont une open source, et à un studio de création personnel.

---

## Mes réalisations

### ✏️ Virgule · correcteur de français local, open source

<a href="https://github.com/Nalro-ia/virgule"><img src="https://raw.githubusercontent.com/Nalro-ia/virgule/main/docs/images/capture-correction.jpg" width="720" alt="Virgule : un texte avec ses fautes soulignées et une fiche d'explication"></a>

Un raccourci sur un texte sélectionné, dans n'importe quelle application Windows : Virgule souligne les fautes, explique la règle et remplace le texte corrigé.

- Grammalecte, des règles écrites pour le projet et LanguageTool en option, fusionnés en une seule liste.
- IA facultative : Ollama sur le PC ou un service compatible OpenAI ; Virgule signale si l'IA a fait disparaître un chiffre, une date ou un lien.
- Qualité mesurée sur un corpus de test : 98 % des fautes détectées, aucune fausse alerte.
- Installeurs construits par GitHub Actions, mises à jour automatiques signées, aucune télémétrie.

`Tauri 2` `Rust` `Svelte 5` `TypeScript` `Ollama` · Licence GPL v3 · [Dépôt](https://github.com/Nalro-ia/virgule) · [Télécharger](https://github.com/Nalro-ia/virgule/releases/latest)

### 💶 Gestionnaire Finance · finances personnelles, 100 % sur le PC

<a href="https://github.com/Nalro-ia/gestionnaire-finance-releases"><img src="https://raw.githubusercontent.com/Nalro-ia/gestionnaire-finance-releases/main/assets/banniere.png" width="720" alt="Tableau de bord de Gestionnaire Finance, thèmes sombre et clair"></a>

Budget, reste à vivre jusqu'à la paie, prélèvements, épargne, patrimoine et prévisions, sans compte en ligne ni accès à la banque.

- Base chiffrée (SQLCipher, AES-256), clé de récupération, copies de secours chiffrées.
- Lecture automatique des fiches de paie en PDF, import de relevés OFX et CSV.
- Assistant IA local (Ollama) qui explique les chiffres, sans rien envoyer sur Internet.
- Mode démonstration avec données fictives ; 8 versions publiées depuis novembre 2026.

`Tauri 2` `Rust` `React` `TypeScript` `SQLCipher` · Logiciel propriétaire, code privé · [Page du logiciel](https://github.com/Nalro-ia/gestionnaire-finance-releases) · [Télécharger](https://github.com/Nalro-ia/gestionnaire-finance-releases/releases/latest)

### 🎬 AetherStudio · studio de création de contenu assisté par IA

<a href="https://github.com/Nalro-ia/AetherStudio-showcase"><img src="https://raw.githubusercontent.com/Nalro-ia/AetherStudio-showcase/main/demo-ecrans.gif" width="720" alt="Visite rapide des écrans d'AetherStudio"></a>

Une idée en langage courant devient un contenu prêt à publier : vidéos courtes avec voix-off et sous-titres, séries en épisodes, ebooks, images et visuels.

- Architecture multi-modèles résiliente : si un service d'IA ne répond pas, le relais passe automatiquement au suivant, jusqu'aux modèles locaux (Ollama). Un texte est toujours relu par un autre modèle que celui qui l'a écrit.
- Traitements locaux : sous-titres Whisper, montage FFmpeg, voix Kokoro et Piper.
- Garde-fous intégrés : avatars toujours originaux, faits sourcés, mention publicitaire obligatoire.
- Application Windows (Tauri) qui démarre son moteur Python toute seule ; 147 tests automatisés.

`Python` `FastAPI` `React` `Tauri 2` `FFmpeg` `Whisper` · Projet personnel, dépôt privé · [Vitrine : captures et exemples](https://github.com/Nalro-ia/AetherStudio-showcase)

### 🛠️ En construction

Une dizaine d'autres projets avancent dans des dépôts privés, dont :

- **Holding digitale autonome** : plateforme de 24 agents IA organisée comme une entreprise (FastAPI, Next.js, Docker). À partir d'un cahier des charges, elle a produit la base d'un premier logiciel, que j'ai ensuite finalisé : **Factur'Libre**, une application de facturation pour freelances (MVP FastAPI + Next.js).
- **Argos** : assistant personnel qui suit mes projets, tâches et décisions (Tauri, Python).
- **Clipping** : logiciel Windows local qui découpe des vidéos longues en clips verticaux.

---

## Mon parcours

**10 ans chez OVHcloud.**

- **Production serveurs (5 ans)** : assemblage, tests et mise en service de serveurs en chaîne industrielle.
- **Déploiement datacenter, infrastructure et réseau (5 ans)** : déploiement d'infrastructures critiques, salles sécurisées, normes ISO, offres de cloud privé.

Sur le terrain, j'ai aussi développé un outil utilisé chaque jour par mon équipe depuis plusieurs mois.

Le datacenter m'a appris la fiabilité, la rigueur des procédures et le respect des données. Je les applique à mes logiciels : tout fonctionne en local, les secrets restent hors du code, les mises à jour sont signées.

## De débutant à deux applications publiées

| Quand | Étape |
|---|---|
| **Mai-juin 2026** | Création de ce compte. J'annonce sur LinkedIn que je suis débutant absolu en développement et je lance un projet ambitieux : une « holding digitale autonome », une plateforme d'agents IA (FastAPI, Next.js, Docker) organisée comme une entreprise. Ce projet est toujours en développement, en parallèle de mes applications. |
| **Été 2026** | Une série de prototypes pour apprendre : assistants IA, facturation, analyse de données sportives, générateur de cartes. Je découvre ce qui marche, et surtout ce qu'il faut pour finir un logiciel. |
| **Novembre 2026** | **Gestionnaire Finance** : première application publiée, avec installeur et mises à jour automatiques. **AetherStudio** devient une application Windows. |
| **Décembre 2026** | **Virgule** : premier projet open source, version 1.0 publiée avec builds automatisés et mises à jour signées. |

## Apprendre en construisant

Je ne suis pas développeur de métier. J'apprends en construisant de vrais logiciels, et chaque projet va plus loin que le précédent.

| | Il y a 6 mois | Aujourd'hui |
|---|---|---|
| **Ce que je produis** | Des prototypes qui tournent sur mon PC | Des applications installables, mises à jour automatiquement chez leurs utilisateurs |
| **Technologies** | Python, interfaces web locales | Applications natives Tauri 2 avec un cœur en Rust, interfaces Svelte et React en TypeScript |
| **Qualité** | Tester à la main | Tests automatisés, intégration continue, qualité de correction mesurée sur un corpus |
| **Sécurité** | Des clés dans un fichier `.env` | Base chiffrée AES-256, clés dans le coffre de Windows, mises à jour signées |
| **Publication** | Rien de public | Deux logiciels publiés, dont un open source, et des installeurs construits par GitHub Actions |
| **Finition** | « Ça marche » | Thèmes, accessibilité (WCAG AA), mode démonstration, documentation utilisateur |

Je développe avec des assistants de code IA, comme beaucoup de développeurs aujourd'hui. Mon rôle : définir le besoin, faire les choix d'architecture, relire, tester, corriger et publier.

## Ce que je sais faire aujourd'hui

**Applications de bureau** : applications Windows complètes en Tauri 2 (Rust + TypeScript), de l'interface à l'installeur. Raccourcis globaux, icône près de l'horloge, démarrage avec Windows, lancement et arrêt automatiques d'un moteur Python. *Virgule, Gestionnaire Finance, AetherStudio.*

**IA locale et multi-modèles** : intégration d'Ollama et des API compatibles OpenAI ; détection du matériel pour conseiller un modèle adapté ; relais automatique d'un fournisseur à l'autre jusqu'au modèle local ; garde-fous sur les réponses de l'IA (chiffres, dates et liens conservés, relecture par un second modèle). *Virgule, Gestionnaire Finance, AetherStudio.*

**Systèmes multi-agents** : plateforme de 24 agents spécialisés organisés comme une entreprise (direction, architecture, production, sécurité), communiquant par bus d'événements ; chaîne qui passe d'un cahier des charges à des livrables puis au code d'un MVP FastAPI / Next.js ; mémoire vectorielle ChromaDB, tâches de fond Celery / Redis, recherche web Tavily. *Holding digitale autonome.*

**Pipelines médias** : génération de vidéos de bout en bout, du script au montage : voix de synthèse, sous-titres Whisper, montage FFmpeg, détection de scènes, ebooks exportés en EPUB et PDF. *AetherStudio.*

**Données et sécurité** : base SQLite chiffrée (SQLCipher), clé de récupération, sauvegardes chiffrées ; lecture de PDF et import de relevés bancaires OFX / CSV ; secrets hors du code, aucune télémétrie. *Gestionnaire Finance.*

**Publication et qualité** : Git et GitHub, intégration continue et builds automatisés (GitHub Actions), mises à jour automatiques signées, tests (Vitest, pytest), mesure de la qualité sur corpus, licences open source et notices tierces. *Virgule, Gestionnaire Finance, AetherStudio.*

**L'héritage du datacenter** : en datacenter, un service ne doit jamais tomber. Je conçois mes logiciels avec la même exigence : une solution de secours quand un service ne répond plus, des sauvegardes automatiques, des données chiffrées et une documentation à jour.

### Technologies utilisées dans mes projets

| | |
|---|---|
| **Langages** | `Rust` `TypeScript` `JavaScript` `Python` `SQL` |
| **Bureau et interfaces** | `Tauri 2` `Electron` `Svelte 5` `React` `Next.js` `Tailwind CSS` `Three.js` `React Three Fiber` |
| **Back-end** | `FastAPI` `Pydantic` `SQLAlchemy` `Alembic` `Celery` `Redis` `JWT` |
| **IA et LLM** | `Ollama` `Claude` `Mistral` `Gemini` `Groq` `LangChain` `ChromaDB` `sentence-transformers` `ONNX Runtime` |
| **Audio, vidéo, image** | `FFmpeg` `faster-whisper` `OpenCV` `PySceneDetect` `Kokoro` `Piper` `Pillow` `Pandoc` |
| **Données** | `SQLite` `SQLCipher` `PostgreSQL` |
| **Outillage** | `Git` `GitHub Actions` `Docker` `Vite` `Vitest` `pytest` `ESLint` |

---

<details>
<summary>🇬🇧 In English</summary>

Datacenter technician at OVHcloud since 2016 (server production, then datacenter deployment). Self-taught desktop app developer since mid-2026: in six months I went from no coding background to two published Windows applications: **Virgule**, an open-source French grammar checker (Tauri, Rust, Svelte, local AI), and **Gestionnaire Finance**, an encrypted personal finance app. I also build **AetherStudio**, a personal AI-assisted content creation studio, and a multi-agent AI platform. I build with AI coding assistants and focus on local-first, privacy-respecting software.

</details>


📫 Me contacter : [LinkedIn](https://www.linkedin.com/in/orlan-shipman-a5601a150/)
