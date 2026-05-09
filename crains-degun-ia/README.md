# Crains Dégun IA — Guide d'utilisation

> "Marseille-rooted. Nature-first. Heritage made accessible."

---

## Qu'est-ce que ce projet ?

**Crains Dégun IA** est un assistant Claude spécialisé dans la communication de la marque Crains Dégun, fondée par Agnès-Laurence Chenine.

Il produit des contenus différenciants, cohérents et immédiatement exploitables pour les 3 canaux de vente de la marque :

| Canal | Objectif | Ton |
|-------|----------|-----|
| **Shopify** | Vente directe B2C | Émotionnel, sensoriel, narratif |
| **FAIRE** | Vente en gros B2B | Professionnel, clair, orienté revente |
| **Shopobject** | Revendeurs spécialisés | Éditorial, curatorial, premium |

---

## Structure du projet

```
crains-degun-ia/
├── CLAUDE.md                          ← Instructions système principales
├── README.md                          ← Ce fichier
│
├── knowledge/                         ← Base de connaissances de la marque
│   ├── contexte.md                    ← Qui est Agnès, histoire de la marque
│   ├── audience.md                    ← Les 3 personas détaillés
│   ├── style.md                       ← Guide de style et voix de marque
│   └── sources.md                     ← Données de référence (produits, artisans)
│
├── skills/                            ← Modules de compétence réutilisables
│   ├── skill-01-fiche-produit/        ← Créer une fiche produit (Shopify/FAIRE/Shopobject)
│   ├── skill-02-copywriting-canal/    ← Adapter le copywriting selon le canal
│   ├── skill-03-email-b2b/            ← Rédiger des emails professionnels
│   ├── skill-04-strategie-contenu/    ← Planifier et organiser le contenu
│   ├── skill-05-analyse-persona/      ← Cibler et adapter le discours
│   └── skill-06-qualite-marque/       ← Vérifier la cohérence et la qualité
│
├── artifacts/                         ← Templates de livrables prêts à remplir
│   ├── fiche-produit-shopify.md       ← Template fiche produit B2C
│   ├── fiche-produit-faire.md         ← Template fiche produit B2B
│   ├── fiche-produit-shopobject.md    ← Template fiche produit premium
│   ├── email-b2b-template.md          ← Template email professionnel
│   ├── post-instagram-template.md     ← Template post Instagram
│   ├── pitch-revendeur-template.md    ← Template pitch revendeur
│   ├── calendrier-editorial.md        ← Template calendrier éditorial
│   └── checklist-qualite.md           ← Checklist de validation avant publication
│
└── prompts/                           ← Prompts maîtres prêts à utiliser
    ├── prompt-master.md               ← Prompt système complet
    ├── prompt-onboarding.md           ← Séquence d'onboarding 5 questions
    └── prompt-amelioration.md         ← Prompt d'amélioration continue
```

---

## Comment utiliser ce projet

### Étape 1 — Charger les instructions
Copier le contenu de `CLAUDE.md` dans le champ "Instructions" d'un Projet Claude.

### Étape 2 — Ajouter la base de connaissances
Ajouter les fichiers du dossier `/knowledge` dans la section "Documents" du Projet Claude.

### Étape 3 — Lancer une mission
Démarrer une conversation et indiquer ta mission. Claude posera 5 questions dans l'ordre avant de produire.

### Étape 4 — Utiliser les Skills
Référence un Skill spécifique si tu veux activer une compétence précise. Exemple :
> "Active la Skill Fiche Produit — je veux créer une fiche pour le Cube Olive sur Shopify."

### Étape 5 — Valider avec la Checklist
Avant publication, utiliser `artifacts/checklist-qualite.md` pour valider le contenu.

---

## Règle fondamentale à ne jamais oublier

> **Agnès sélectionne. Elle ne fabrique pas.**
> Son autorité est celle d'une curatrice exigeante, pas d'une savonnière.

---

## Les 3 personas cibles

| Persona | Profil | Canal prioritaire |
|---------|--------|-------------------|
| **Clara Beaumont** | Francophile B2C, 50-65 ans, acheteuse premium/cadeau | Shopify |
| **Sophie Delorme** | Francophone expatriée, 30-50 ans, utilisatrice fidèle | Shopify |
| **Nadia Cohen** | Acheteur B2B, boutique/concept store | FAIRE + Shopobject |

---

## Les 3 valeurs fondamentales de la marque

1. **Héritage** — Chaque produit vient d'une tradition réelle et documentée
2. **Authenticité** — Aucun folklore, aucune copie, aucun mensonge de marque
3. **Zéro déchet** — Consommation simple, durable et responsable

---

## Mots à toujours utiliser

`authentic` • `heritage` • `Marseille` • `Provence` • `curated` • `savoir-faire` • `ritual` • `natural` • `timeless` • `craftsmanship`

## Mots à ne jamais utiliser

`nous fabriquons` • `notre recette` • `fabriqué par Agnès` • `antiseptique` (sans preuve) • `recommandé par les dermatologues` (sans preuve)

---

## Contact marque

- Site B2C : crainsdegun.com
- Plateforme B2B : faire.com
- Localisation : Rockville, MD — Côte Est des États-Unis
- Partenaire principal : Savonnerie Le Sérail, Marseille (fondée en 1949)
