# Un seul Dataflow Gen2, trois environnements : piloter source, logique et destination avec la bibliothèque de variables Fabric

*Guide pas à pas : Dataflow Gen2 (CI/CD), bibliothèque de variables et pipelines de déploiement Microsoft Fabric*

---

## Le problème

Vous développez un Dataflow Gen2 dans un espace de travail **Dev**. Il lit un Lakehouse et écrit dans un Warehouse. Vous le déployez vers **Test**, puis vers **Prod**, avec un pipeline de déploiement Fabric... et il continue de lire et d'écrire dans **Dev**.

C'est normal : par défaut, Dataflow Gen2 crée des **références absolues** vers les éléments Fabric (Lakehouse, Warehouse), c'est-à-dire des GUID d'espace de travail et d'élément codés en dur. Et les règles de déploiement ne permettent pas de modifier la logique d'un dataflow.

**La solution présentée ici :** une **bibliothèque de variables** dans chaque espace, avec un jeu de valeurs actif par étape (Dev, Test, Prod). Le dataflow lit ses variables au début de chaque exécution. Résultat : **la même définition de dataflow, déployée sans aucune modification**, lit sa propre source, applique sa propre logique et écrit dans sa propre destination à chaque étape.

---

## Ce que vous allez construire

| Étape | Espace de travail | Source lue | Filtre appliqué | Destination écrite |
|---|---|---|---|---|
| Développement | DF-Demo-Dev | LH_Source (Dev) | Territoire = Québec | WH_Cible (Dev) |
| Test | DF-Demo-Test | LH_Source (Test) | Territoire = Ontario | WH_Cible (Test) |
| Production | DF-Demo-Prod | LH_Source (Prod) | Territoire = Atlantique | WH_Cible (Prod) |

Chaque ligne écrite porte une colonne **Environnement** (DEV, TEST ou PROD) : la preuve visuelle que la bonne configuration a été utilisée.

![Pipeline](01.png)

---

## Prérequis

- Une capacité Fabric et les droits d'administrateur ou de membre sur trois espaces de travail.
- Les bibliothèques de variables activées pour votre organisation.
- Un **Dataflow Gen2 avec CI/CD** (c'est le cas par défaut pour tout nouveau Dataflow Gen2). L'intégration des variables n'est disponible que pour ce type de dataflow.
- Un jeu de données avec une colonne de territoire. Nous avons utilisé une table `dimension_city` au schéma Wide World Importers (62 villes canadiennes, colonne `SalesTerritory`). L'échantillon Wide World Importers de Fabric fonctionne aussi.

---

## Étape 1 : préparer les données de référence (une seule fois)

Pour éviter de copier les données dans chaque environnement :

1. Créez un espace **hors pipeline**, par exemple `DF-Demo-Data`, avec un Lakehouse `LH_Reference`.
2. Chargez-y votre table `dimension_city` (fichier CSV, puis *Load to table*).
3. Dans l'espace Dev, créez un Lakehouse `LH_Source` et ajoutez un **raccourci OneLake** `dimension_city` qui pointe vers la table de `LH_Reference`.

💡 Gardez tous les espaces dans la **même région** Fabric.

![DEV](02.png)

---

## Étape 2 : créer la cible et déployer le stockage en premier

1. Dans Dev, créez un Warehouse `WH_Cible`.
2. Dans le pipeline de déploiement, déployez **uniquement LH_Source et WH_Cible** de Dev vers Test, puis de Test vers Prod.

**Pourquoi cet ordre ?** Les éléments de Test et de Prod doivent exister avant que vous puissiez noter leurs identifiants (GUID) et remplir la bibliothèque de variables.

3. Dans Test et Prod, vérifiez que le raccourci `dimension_city` de LH_Source pointe bien vers LH_Reference.

💡 Utilisez des noms **neutres** (`LH_Source`, pas `LH_Dev_Source`) : le même nom sera présent à chaque étape.

![alt text](03.png)

---

## Étape 3 : relever les identifiants

Ouvrez chaque élément : les GUID figurent dans l'URL, après `/groups/` pour l'espace de travail, puis après le type d'élément pour le Lakehouse ou le Warehouse.

| Identifiant | Dev | Test | Prod |
|---|---|---|---|
| ID de l'espace | ... | ... | ... |
| ID de LH_Source | ... | ... | ... |
| ID de WH_Cible | ... | ... | ... |

---

## Étape 4 : créer la bibliothèque de variables

Dans l'espace Dev : **New item, puis Variable library**, nommée `VL_Config`.

1. Créez cinq variables (type **String**) :

| Variable | Default (Dev) | Test | Prod |
|---|---|---|---|
| WorkspaceId | GUID espace Dev | GUID espace Test | GUID espace Prod |
| LakehouseId | GUID LH_Source Dev | GUID LH_Source Test | GUID LH_Source Prod |
| WarehouseId | GUID WH_Cible Dev | GUID WH_Cible Test | GUID WH_Cible Prod |
| Territory | Québec | Ontario | Atlantique |
| Environnement | DEV | TEST | PROD |

2. Le jeu **Default** sert à Dev. Ajoutez deux jeux alternatifs avec **Add value set** : `Test` et `Prod`.
3. Enregistrez.

💡 Vérifiez que chaque GUID est **complet** (36 caractères). Un GUID tronqué n'affiche aucun avertissement et ne casse qu'à l'exécution.

![alt text](04.png)

---

## Étape 5 : créer le dataflow et ses requêtes de variables

1. Dans Dev, créez un **Dataflow Gen2** nommé `DF_City`.
2. Pour chaque variable, créez une **requête vide** (*Get data, puis Blank query*), renommez-la exactement comme la variable et collez :

```m
Variable.ValueOrDefault("$(/**/VL_Config/WorkspaceId)", "<GUID complet de l'espace Dev>")
```

Faites de même pour `LakehouseId`, `WarehouseId`, `Territory` et `Environnement`.

**Comment lire cette ligne :**
- `/**/` désigne l'espace de travail courant : le dataflow lit la bibliothèque de **son propre espace**, donc celle de Test une fois déployé en Test ;
- `VL_Config/WorkspaceId` désigne la bibliothèque et la variable ;
- le second argument est la valeur de secours, utilisée si la variable est introuvable. L'éditeur Power Query affiche cette valeur pendant la conception.

⚠️ **Désactivez le staging sur chaque requête de variable** (clic droit, puis décocher *Enable staging*). Le nom de la requête passe en *italique*. Sinon, la valeur devient une table chargée, et l'exécution échoue avec une erreur du type :
`The key didn't match any rows in the table... Key = [lakehouseId = Table.FromRecords({})]`

![alt text](05.png)
---

## Étape 6 : une source pilotée par variables

Connectez-vous à LH_Source avec le connecteur Lakehouse, choisissez `dimension_city`, puis ouvrez l'**éditeur avancé** et remplacez les GUID par les requêtes de variables :

```m
let
    Source = Lakehouse.Contents(null),
    Navigation = Source{[workspaceId = WorkspaceId]}[Data],
    #"Navigation 1" = Navigation{[lakehouseId = LakehouseId]}[Data],
    #"Navigation 2" = #"Navigation 1"{[Id = "dimension_city", ItemKind = "Table"]}[Data],
    #"Filtered rows" = Table.SelectRows(#"Navigation 2", each [SalesTerritory] = Territory),
    #"Removed columns" = Table.RemoveColumns(#"Filtered rows", {"ValidFrom", "ValidTo", "LineageKey"}),
    #"Added env" = Table.AddColumn(#"Removed columns", "Environnement", each Environnement, type text)
in
    #"Added env"
```

Trois éléments sont pilotés par variables dans cette requête :
- **la source** (`WorkspaceId`, `LakehouseId`) ;
- **la logique** (le filtre `Territory`) ;
- **un marqueur** (la colonne `Environnement`).

💡 Les noms des requêtes sont **sensibles à la casse** : `WorkspaceId` n'est pas `WorkspaceID`.

![alt text](06.png)

---

## Étape 7 : une destination pilotée par variables (l'étape la moins visible)

1. Configurez d'abord la destination normalement : **Add data destination, puis Warehouse**, choisissez `WH_Cible`, nouvelle table `dimension_city`, méthode **Replace**.
2. Passez en **vue diagramme** (*Diagram view*). Sur la carte de la requête, cliquez sur l'**icône de destination**, puis sur **Advanced editor**.

⚠️ Cette option n'apparaît **qu'en vue diagramme**. Elle n'est ni dans l'assistant de destination ni dans la liste des requêtes.

3. Remplacez les références par les variables :

```m
let
    Pattern = Fabric.Warehouse([HierarchicalNavigation = true, CreateNavigationProperties = false]),
    Navigation_1 = Pattern{[workspaceId = WorkspaceId]}[Data],
    Navigation_2 = Navigation_1{[warehouseId = WarehouseId]}[Data],
    Navigation_3 = Navigation_2{[Schema = "dbo"]}[Data],
    TableNavigation = Navigation_3{[Name = "dimension_city"]}?[Data]?
in
    TableNavigation
```

💡 Après une édition avancée, l'assistant graphique de destination ne peut plus modifier ce script. Faites vos réglages (table, méthode, mappage) **avant**.

![alt text](07.png)

---

## Étape 8 : exécuter et valider dans Dev

**Save & run**, puis dans le point de terminaison SQL de WH_Cible (Dev) :

```sql
SELECT Environnement, SalesTerritory, COUNT(*) AS NbVilles
FROM dbo.dimension_city
GROUP BY Environnement, SalesTerritory;
```

Résultat avec notre jeu de données : **DEV | Québec | 14**.

💡 Enregistrez cette requête (*Save as*) pour la relancer à chaque étape.

![alt text](08.png)

![alt text](09.png)

---

## Étape 9 : déployer vers Test, puis vers Prod

1. Dans le pipeline, déployez **VL_Config** et **DF_City** de Dev vers Test.
2. Dans DF-Demo-Test, ouvrez VL_Config, puis **...** et **Set as active** sur le jeu **Test**, et enregistrez.

⚠️ Le jeu actif est un **paramètre propre à chaque espace de travail** : un déploiement ne l'écrase pas. Il faut donc l'activer manuellement la première fois dans chaque étape.

3. Actualisez DF_City dans Test et lancez la requête SQL. Résultat : **TEST | Ontario | 12**.
4. Recommencez de Test vers Prod avec le jeu **Prod**. Résultat : **PROD | Atlantique | 10**.

🔎 **Preuve d'isolation :** relancez la requête dans WH_Cible (Dev). Elle doit toujours afficher uniquement **DEV | Québec | 14**.


![alt text](10-1.png)

![alt text](11.png)
---

## Les pièges que nous avons rencontrés

| Symptôme | Cause | Correctif |
|---|---|---|
| Erreur « Key didn't match any rows… Table.FromRecords({}) » | Staging activé sur une requête de variable | Décocher *Enable staging* (nom en italique) |
| Impossible de trouver l'éditeur avancé de la destination | L'option n'existe qu'en vue diagramme | Vue diagramme, icône de destination, Advanced editor |
| Fonctionne en conception, échoue à l'exécution | GUID de secours tronqué ou copié d'un exemple | Coller les GUID complets |
| Test écrit encore dans Dev | Jeu de valeurs non activé dans l'espace cible | *Set as active* dans chaque espace après le premier déploiement |
| Une variable semble ignorée | Nom de requête avec une casse différente | Aligner exactement les noms |

🔐 **Bonne pratique de sécurité :** une valeur de secours qui pointe vers Dev peut, en cas de problème, faire lire ou écrire Dev depuis la Prod. Pour un usage en production, envisagez `Variable.Value` (sans valeur de secours, l'exécution échoue franchement). Limitez aussi les droits d'écriture sur la bibliothèque de variables.

---

## Limites à connaître

- La bibliothèque de variables doit se trouver **dans le même espace** que le dataflow.
- Types pris en charge : booléen, date et heure, GUID, entier, nombre et chaîne uniquement.
- Les variables **ne modifient pas les connexions**, ni le **mappage de schéma** de la destination.
- Les valeurs sont lues **au début de l'exécution** ; une modification en cours d'exécution n'a pas d'effet.
- Le lignage ne montre pas le lien entre le dataflow et la bibliothèque.
- Les règles de déploiement ne modifient ni les connexions ni la logique du dataflow.

---

## Pour aller plus loin

- **Références relatives :** pour les éléments du même espace, le nœud *(Current Workspace)* des connecteurs Fabric évite les GUID. C'est plus simple, mais moins flexible pour la logique métier.
- **Dataflows paramétrés :** des paramètres publics transmis par une activité Dataflow d'un pipeline Fabric ou par l'API REST.
- **Orchestration :** planifier DF_City dans chaque étape avec un pipeline Fabric.

---

## Glossaire

| Terme | Définition |
|---|---|
| Dataflow Gen2 (CI/CD) | Dataflow Power Query de Fabric qui prend en charge Git et les pipelines de déploiement |
| Pipeline de déploiement | Outil Fabric qui fait passer des éléments d'un espace à l'autre (Dev, Test, Prod) |
| Bibliothèque de variables | Élément Fabric qui centralise des valeurs de configuration au niveau d'un espace |
| Jeu de valeurs (value set) | Ensemble de valeurs alternatives pour les variables ; un seul est actif par espace |
| Valeur de secours | Second argument de `Variable.ValueOrDefault`, utilisé si la variable est introuvable |
| Staging | Chargement intermédiaire d'une requête dans un stockage Fabric avant la destination |
| Raccourci OneLake | Pointeur vers des données d'un autre emplacement, sans copie |
| Référence absolue | Référence à un élément par ses GUID d'espace et d'élément |
| Référence relative | Référence à un élément par son nom dans l'espace courant |

---

## Références

- CI/CD and ALM solution architectures for Dataflow Gen2 : https://learn.microsoft.com/en-us/fabric/data-factory/dataflow-gen2-cicd-alm-solution-architecture
- Variable references in a Dataflow (tutoriel) : https://learn.microsoft.com/en-us/fabric/data-factory/dataflow-gen2-variable-references
- Use Fabric variable libraries in Dataflow Gen2 : https://learn.microsoft.com/en-us/fabric/data-factory/dataflow-gen2-variable-library-integration
- Dataflow Gen2 with CI/CD and Git integration : https://learn.microsoft.com/en-us/fabric/data-factory/dataflow-gen2-cicd-and-git-integration
- Get started with variable libraries : https://learn.microsoft.com/en-us/fabric/cicd/variable-library/get-started-variable-libraries
- Value sets in variable libraries : https://learn.microsoft.com/en-us/fabric/cicd/variable-library/value-sets
- Tutorial: Use variable libraries : https://learn.microsoft.com/en-us/fabric/cicd/variable-library/tutorial-variable-library

---