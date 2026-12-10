# Journal des prompts – Impulsion Running

**LLM utilisé :** ChatGPT (OpenAI), modèle GPT-6.  
**Projet :** site vitrine fictif de coaching running à Lyon, réalisé dans le cadre du TP M2 STAPS – Communication digitale.

Les prompts ci-dessous retracent les principales étapes de production. Les réponses ont été relues et adaptées ; les hypothèses et limites sont signalées dans le site.

## Prompt 1 – Définition du concept et du positionnement
**Prompt utilisé :** « Propose un concept crédible de site vitrine dans le domaine du sport pour un TP de Master 2 STAPS en communication digitale. Définis l’activité, la zone géographique, le problème client et une proposition de valeur différenciante. »

**Apport et recul critique :** ce prompt a permis de cadrer un service de coaching running accessible aux débutants et aux personnes en reprise. Le choix de Lyon sert de terrain local fictif cohérent. Le projet, les coordonnées et l’activité ne doivent pas être présentés comme une entreprise réellement existante.

## Prompt 2 – Personas et objectifs SMART
**Prompt utilisé :** « Pour ce service de coaching running fictif à Lyon, construis un persona principal et un persona secondaire avec âge, profession, pratique, besoins, freins, habitudes numériques et canaux d’acquisition. Propose trois objectifs SMART réalistes sur trois mois. »

**Apport et recul critique :** les personas ont permis d’orienter les messages vers le manque de temps, la peur de reprendre trop vite et le besoin de progressivité. Les objectifs chiffrés sont des hypothèses de lancement et non des performances constatées ; ils devront être ajustés à partir des données réelles.

## Prompt 3 – Pipeline et KPI
**Prompt utilisé :** « Construis un tunnel de conversion pour un coach running : visiteur, lead, lead qualifié, opportunité, client et fidélisation. Pour chaque étape, indique l’action du visiteur, l’action de l’organisation, un indicateur et un taux estimé. Propose 6 à 8 KPI avec formule, cible, outil et fréquence. »

**Apport et recul critique :** la réponse a fourni une structure mesurable qui relie le trafic aux demandes puis aux clients. Les taux ont été harmonisés avec une hypothèse de 900 visiteurs, 36 leads et environ 6 clients sur trois mois. Ils restent indicatifs et devront être testés.

## Prompt 4 – Architecture et rédaction du site
**Prompt utilisé :** « Génère un site vitrine multipage en HTML5 et CSS3 pour Impulsion Running. Il faut au minimum six pages, un menu identique sur chaque page, une seule feuille style.css, un design responsive, des contenus concrets, des appels à l’action et une page Informations comportant les huit rubriques marketing du brief. »

**Apport et recul critique :** ce prompt a permis de produire une architecture cohérente de six pages : accueil, présentation, offres, informations, formulaire et contact/FAQ. Le code a été organisé avec une feuille CSS partagée et des chemins relatifs pour faciliter l’ouverture locale. Les pages et liens doivent être testés dans le navigateur avant dépôt.

## Prompt 5 – Formulaire, RGPD et contrôle qualité
**Prompt utilisé :** « Prépare 8 à 10 questions de Google Forms adaptées à une demande de coaching running. Limite la collecte aux données utiles, distingue le consentement nécessaire au traitement de la demande d’une éventuelle inscription newsletter, ajoute une information RGPD et une checklist de vérification avant rendu. »

**Apport et recul critique :** la proposition comprend des questions sur le contact, la zone, le niveau, l’objectif, l’échéance, l’offre et la source d’acquisition. Le lien Google Forms ne peut pas être créé automatiquement depuis le site : il reste à créer et à remplacer par l’URL réelle. Les mentions RGPD sont un modèle pédagogique à faire valider avant toute collecte réelle.

## Sources et crédits des visuels
Les trois illustrations SVG (`running-hero.svg`, `coaching.svg`, `parcours.svg`) ont été créées spécifiquement pour ce projet à l’aide d’un code vectoriel original. Elles ne proviennent pas d’une banque d’images externe et ne représentent pas des photographies de personnes ou de lieux réels.

## Vérifications et limites avant le rendu
- Le site comporte six pages HTML et une feuille de style externe commune.
- Le menu est identique et les liens internes utilisent des chemins relatifs.
- Les illustrations locales possèdent un texte alternatif (`alt`).
- La page Informations contient les huit rubriques demandées, un pipeline, des KPI, un calendrier éditorial, des risques et des éléments RGPD.
- Les tarifs, budgets, coordonnées, volumes et taux sont des hypothèses fictives explicitement signalées.
- **Action indispensable :** créer le Google Forms réel, rendre son accès disponible à toute personne disposant du lien, puis remplacer le lien provisoire de `formulaire.html`.
- Tester l’affichage mobile, les liens et le formulaire depuis un autre compte avant de rendre l’archive.
