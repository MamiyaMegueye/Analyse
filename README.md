# Enquête terrain — compteurs à faible consommation (SNDE)

Tableau de bord HTML autonome (un seul fichier, `index.html`) : cartes cliquables, répartition,
graphes par secteur et par type de compteur, facteurs, listes des non conformes et des anomalies.

## Utilisation
1. Ouvrir `index.html` dans Chrome (ou le site GitHub Pages).
2. Cliquer **Importer (.xlsx)** et choisir le fichier d'enquête.
   Colonnes attendues : `Centre`, `Secteur`, `Référence`, `Adresse`, `N° compteur CRM`,
   `Index mémoire`, `Compteur Site`, `IS`, `Type compteur`.
3. Les données restent **dans le navigateur** (rien n'est envoyé sur Internet) et sont gardées
   pour la prochaine ouverture ; « Réinitialiser à zéro » les efface.

## Règles de calcul
- IS chiffré : conso = IS − Index mémoire (relevé calculable)
- Compteur site ≠ compteur CRM : **Non conforme** (IS = index non enregistré)
- IS = `DD` : compteur déposé ; IS = `BD` : branchement direct
- Autres IS (vide, Inaccessible, Introuvable, PF) : hors étude (à revisiter)
- Conso < 0 : anomalie à corriger ; volume à facturer = somme des conso > 0
- Références exclues (erreurs de ciblage du releveur) : liste `EXCLUS` dans `index.html`

## Modifier le code
Tout est dans `index.html` : styles (`<style>`), calculs et graphes (dernier `<script>`, d3 v7 intégré).

⚠️ Ne jamais mettre de fichier d'enquête (.xlsx) ni de version avec données intégrées dans ce dépôt.
