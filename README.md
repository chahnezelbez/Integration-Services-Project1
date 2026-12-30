# Data Warehouse et ETL avec SSIS, SQL Server et Power BI

Chaîne décisionnelle complète : chargement de fichiers CSV, zone de staging, Data Warehouse historisé (SCD type 2) et tableau de bord Power BI.

Projet réalisé par **Chahnez El Bez** pendant un stage à la Banque Centrale de Tunisie (juillet – août 2026).

> **Confidentialité** : ce dépôt contient uniquement le code des packages et la structure du rapport. Aucune donnée n'est incluse : le fichier Power BI est livré sans ligne chargée.

## Architecture

```mermaid
flowchart LR
    A[5 sources CSV] -->|MASTER_STG| B[(Staging<br/>SQL Server)]
    B -->|MASTER_DWH| C[(Data Warehouse<br/>4 dimensions SCD2 + faits)]
    C --> D[Rapport Power BI<br/>mesures DAX]
    B -.-> L[(ETL_LOG)]
    C -.-> L
```

## Ce que fait le projet

| Étape | Packages | Rôle |
|---|---|---|
| Orchestration | `MASTER_STG`, `MASTER_DWH` | Exécutent les packages dans l'ordre : staging, dimensions, puis faits |
| Staging | `REFERENTIEL_*_STG`, `MOUVEMENTS` | Lisent les CSV, convertissent les types, vident puis rechargent les tables |
| Dimensions | `PKG_DIM_*`, `DIM_ANNEXE` | Détectent les nouveautés et les changements, gèrent l'historique |
| Faits | `fqctMouvments` | Remplace les codes métier par les clés du Data Warehouse, puis charge les faits |
| Restitution | `bqnque.pbix` | Rapport Power BI avec 26 mesures DAX |

## Choix techniques

**Historisation SCD type 2.** Pour chaque dimension, un Lookup compare la source à la version active :

- code inconnu : insertion d'une nouvelle ligne ;
- libellé modifié : l'ancienne version est fermée (`EST_ACTIF = 0`, `DATE_FIN_VALIDITE`), une nouvelle est créée ;
- aucun changement : rien n'est écrit.

**Relance sans doublon.** Les tables de staging et de faits sont vidées avant chaque chargement. Relancer un package donne le même résultat.

**Contrôle des clés.** Les faits passent par 5 Lookups (4 dimensions et le calendrier). Un code sans correspondance est traité comme une erreur, pas ignoré.

**Journalisation.** Chaque package écrit dans `ETL_LOG` : début, fin, état, lignes lues, lignes insérées et message d'erreur en cas d'échec.

**Archivage.** Les fichiers sources traités sont déplacés dans un dossier d'archive, avec la date et l'heure dans leur nom.

## Technologies

SSIS · SQL Server 2019 · T-SQL · Power BI · DAX · Visual Studio

## Ouvrir le projet

1. Ouvrir `Integration Services Project1.sln` dans Visual Studio avec l'extension *SQL Server Integration Services Projects*.
2. Créer deux bases SQL Server, `STG` et `DW`, avec les tables utilisées par les packages.
3. Adapter les gestionnaires de connexions et les variables de chemin à votre machine.
4. Exécuter `MASTER_STG.dtsx`, puis `MASTER_DWH.dtsx`.

Les fichiers sources et les scripts de création des tables ne sont pas fournis.

## Pistes d'amélioration

- Remplacer les chemins et le nom du serveur par des paramètres de projet.
- Rattacher chaque fait à la version de la dimension valide à sa date, et non à la version active.
- Charger les faits de façon incrémentale.

## Contact

Chahnez El Bez · [Portfolio](https://chahnezelbez.github.io/cv/) · [LinkedIn](https://www.linkedin.com/in/chahnez-el-bez-753aa6270)
