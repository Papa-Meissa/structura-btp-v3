# Site vitrine — v3 "Le Dossier de Chantier" (refonte design complète)

Refonte complète du design (pas un import de mockup cette fois) pour STRUCTURA BTP, sur le même contenu localisé que [../site-final-v2/](../site-final-v2/) (Hann Mariste, Dakar). Objectif du brief : projeter **expertise, fiabilité, professionnalisme** — un design "qui parle en premier" à des prospects BTP, sans tomber dans le générique ni dans le tape-à-l'œil.

## Parti pris de design

**Le concept : "le dossier de chantier".** Plutôt qu'un site vitrine décoratif, le site est construit comme un document de chantier sérieux — rapport technique, cahier des charges, sceau de conformité — parce que c'est littéralement ce qu'un client BTP veut voir : de la rigueur documentée, pas des promesses marketing.

### Palette

| Rôle | Couleur | Pourquoi |
|---|---|---|
| Fond sombre / texte | `#15191D` graphite | Plus sobre et plus "acier" qu'un noir pur — évoque la charpente métallique, pas le luxe tech |
| Fond clair | `#F1EFEA` béton | Gris-beige littéral du béton, pas un cream éditorial |
| Accent unique | `#8A5D18` → `#A6721E` laiton/laiton clair | Rappelle les outils de précision (niveau, mètre laser) plutôt que l'orange "sécurité chantier" — plus haut de gamme, un seul accent utilisé avec discipline |

Une seule couleur d'accent, utilisée partout de la même façon (CTA, chiffres clés, numéros de section) : c'est ce qui donne l'impression de rigueur plutôt que de décoration.

### Typographie

- **Roboto Slab** (titres) — une slab serif : empattements lourds, monumentaux, "porteurs". Le choix n'est pas neutre : une slab serif évoque littéralement une dalle, une fondation, quelque chose qui supporte une charge. C'est un contrepoint direct aux polices bâton habituelles.
- **Public Sans** (texte courant) — la typographie du design system du gouvernement américain (USWDS) : conçue pour la lisibilité et la confiance institutionnelle, pas pour l'esthétique. Choisie pour la clarté demandée dans le brief : un client BTP doit trouver l'info vite.

### Motif signature : le sceau

Un sceau circulaire (anneau + pointillés façon tampon de conformité + initiales) sert de logo, puis réapparaît en grand format dans la section certifications, et en miniature (icône de validation) sur chaque projet du portfolio à côté de l'année de livraison. C'est le seul élément décoratif du site — tout le reste est discipliné (grille, filets, typographie) — et il porte un vrai sens : "chantier vérifié, conforme".

Entre chaque section, un filet laiton de 2px ("joint de contrôle") sépare les bandes claires/sombres — référence directe aux joints de dilatation qu'on coupe dans une dalle béton pour contrôler la fissuration.

## Structure & hiérarchie (recommandations appliquées)

1. **Header** — sceau + nom, téléphone visible en permanence, CTA "Demander un devis" toujours accessible (même vocabulaire partout, jamais "Nous contacter" à un endroit et "Devis" à un autre)
2. **Hero plein cadre** — vraie photo de chantier, promesse en 3 phrases courtes ("Construire solide. Livrer à l'heure. Sans compromis.") : la confiance doit s'installer en 3 secondes
3. **Bandeau de confiance** — juste sous le hero, en chiffres, façon en-tête de courrier officiel : 27 ans, 340+ chantiers, 98% délais, 45 collaborateurs. C'est la preuve immédiate demandée par le brief, avant même de dérouler l'argumentaire
4. **"Pourquoi nous choisir"** — 4 points en liste structurée (pas des icônes décoratives) : rigueur, sécurité, délais, transparence. Nouvelle section par rapport aux versions précédentes : c'est elle qui porte la crédibilité, donc elle vient tôt
5. **Services** — les 3 métiers, présentés comme des lignes de cahier des charges numérotées, pas des cartes glossy
6. **Réalisations** — la preuve par l'image : grandes photos, légendes factuelles (m², date de livraison, tampon "vérifié")
7. **Certifications & garanties** — remontée plus haut que dans les versions précédentes : pour un client BTP, la conformité réglementaire est un critère de décision, pas une mention en bas de page
8. **Témoignages** — sobres, façon registre plutôt que bulles de dialogue
9. **FAQ** — objections pratiques (délais, zone d'intervention, garantie)
10. **CTA final + footer** — même bouton, même formulation, une dernière fois

## Comparaison avec les versions précédentes

- **v1** (blueprint bleu marine/orange) et **v2** (Modernist rouge/noir, import du mockup Claude Design) restent intactes, non modifiées.
- **v3** est une conception originale, pas un habillage du mockup : structure, composants et hiérarchie ont été repensés pour le brief "expertise/fiabilité/professionnalisme".

## État du contenu — toujours fictif

Comme pour la v2 : nom "STRUCTURA BTP", adresse, téléphone (+221 33 832 45 67), chiffres, projets et témoignages sont **inventés** pour ce mockup, avec les mêmes photos de stock (voir [assets/images/CREDITS.md](assets/images/CREDITS.md), y compris l'avertissement sur les portraits de témoignages). Rien à publier tel quel.

## Structure des fichiers

```
site-final-v3/
├── index.html            # Accueil
├── services.html         # Gros œuvre, génie civil, maîtrise d'œuvre
├── realisations.html     # Portfolio de 6 chantiers
├── contact.html          # Formulaire + coordonnées
└── assets/
    ├── styles.css         # Système de design complet (tokens + composants)
    ├── script.js           # Menu mobile + confirmation formulaire
    └── images/             # Mêmes photos que site-final-v2
```

Site statique, sans dépendance ni build : ouvrir `index.html` dans un navigateur.
