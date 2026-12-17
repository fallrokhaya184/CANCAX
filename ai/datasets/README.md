
# GANCAX — Dataset botanique

## 1. Présentation

Le dataset GANCAX a pour objectif de constituer une base d'images de plantes présentes au Sénégal afin de développer un système intelligent d'identification botanique.

Le système devra reconnaître les espèces végétales à partir de photographies représentant différentes parties de la plante.

## 2. Périmètre géographique

- Pays cible : Sénégal.
- Espèces : plantes sauvages et cultivées présentes au Sénégal.
- Couverture régionale : les 14 régions du Sénégal, selon la disponibilité des observations.

## 3. Parties de plantes

Les catégories visuelles recherchées sont :

- leaf : feuille ;
- flower : fleur ;
- fruit : fruit ;
- bark : écorce ;
- whole_plant : plante entière ;
- unknown : partie non déterminée.

## 4. Sources de données

Les sources envisagées sont :

- GBIF : observations et photographies de biodiversité.
- iNaturalist : observations photographiques et identifications communautaires.
- POWO (Kew) : vérification taxonomique des espèces.

Chaque photographie devra conserver sa source, sa référence originale et sa licence.

## 5. Organisation des données

- raw/ : données originales collectées.
- validated/ : données vérifiées et exploitables.
- rejected/ : données inutilisables ou erreurs confirmées.
- processed/ : données préparées pour le Deep Learning.

## 6. Politique de validation

Les observations seront réparties selon leur statut :

- pending : en attente de vérification ;
- validated : identification suffisamment vérifiée ;
- rejected : donnée incorrecte ou inutilisable.

Seules les données validées pourront être utilisées pour l'entraînement du modèle.

Les observations incertaines seront conservées séparément.

## 7. Contrôle qualité

Chaque image fera l'objet de contrôles portant sur :

- la qualité visuelle ;
- l'identification botanique ;
- les doublons ;
- la provenance ;
- la licence d'utilisation ;
- la cohérence des métadonnées.

## 8. Préparation du dataset

Les données validées seront réparties en trois ensembles :

- Train : entraînement ;
- Validation : réglage du modèle ;
- Test : évaluation finale.

Les images provenant d'une même observation ou d'une même série devront rester dans le même ensemble afin de limiter les fuites de données.

## 9. Traçabilité

Chaque image devra être associée à un identifiant unique et à ses informations d'origine.

Aucune identification botanique ou information géographique ne devra être inventée.

