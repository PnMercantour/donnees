# geonature_synthese

## Schéma
Sources et structure de la donnée utile à la construction des projets : [geonature_synthese](../bd_pnm/geonature_synthese.md).

---

## Projet **geonature_synthese**

Projet par défaut du schéma, enregistré dans le schéma du même nom sur PostgreSQL : _service projets_.  
Il permet de **visualiser dans QGIS les observations naturalistes** du Parc renseignées dans GeoNature.   
D'autres éléments peuvent être joints aux observations :   

- La maille 1km associée à l'observation → on en déduit combien d'observations compte chaque maille ; 
- Les notions de patrimonialité et protection → on détaille chaque liste des statuts de protection, listes rouges ou autres concernant les espèces observées ; 
- Agregation par maille et par année, ou par groupe INPN.

    ![](./img/projet_geonature_synthese.png)


### Les couches

|Couche|Ce qu'elle montre|
|:--|:--|
|Limites de zones|Les limites du coeur de Parc & les communes de l'aire optimale d'adhésion.|
|statuts_protections_taxons|Table sans géométrie : les statuts & protections de chaque taxon. Elle sert à la [jointure  (voir ci-dessous)](#la-jointure-des-statuts).|
|détail des observations geonature|Une observation = un point, avec les attributs TaxRef, la maille et les statuts+protections de l'espèce. Filtrée au chargement sur `une année` et une liste de `cd_ref` pour limiter le chargement de données.|
|agregation par maille, par cd_ref et par an|Le nombre d'observations par maille. Filtrée sur `annee = 2023`, et dans la symbologie par `sum("n_obs", group_by:="maille")`, qui additionne les valeurs des mailles superposées (une ligne par taxon).|
|par groupe_inpn|Le nombre d'observations par maille et par groupe INPN 1-2, sur le même modèle.|

!!! warning "Ne retirez pas la couche « statuts_protections_taxons »"
    C'est elle qui relie chaque `cd_ref` aux quatre champs de statuts. Sans elle, la jointure ne fonctionne plus et les champs `protection`, `liste_rouge`, `reglementation` et `autres_statuts` disparaissent de la couche « détail des observations geonature ».

### Lire les statuts d'une observation

Avec l'outil **Identifier les entités** ou dans la table attributaire de la couche « détail des observations geonature », les statuts de l'espèce apparaissent dans quatre champs :

|Champ|Ce qu'on y trouve|
|:--|:--|
|protection|Protections nationale [PN] <br> Régionale - PACA [PR] <br> Départementales - 04/06 [PD]|
|liste_rouge|Listes rouges mondiale [LRM] <br> Européenne [LRE] <br> Nationale [LRN] <br> Régionale - PACA [LRR] <br> Avec la catégorie UICN : préoccupation mineure, quasi menacée, vulnérable, en danger, en danger critique, données insuffisantes... |
|reglementation|Réglementations départementales (04 et 06) et nationales (interdiction d'introduction, lutte contre certaines espèces...)|
|autres_statuts|Tous les autres statuts : Natura 2000, PNA, conventions internationales, priorité d'action publique, SCAP, sensibilité, ZNIEFF...|

![](./img/liste_protections_statuts.png)

Une cellule peut contenir plusieurs statuts, au format `Libellé [CODE] : valeur`. Pour les statuts départementaux, le numéro du département suit le code (`[PD-06]`). Ouvrez la vue formulaire pour lire une cellule en entier. `NULL` signifie que l'espèce n'a aucun statut de ce type sur le territoire. Ce formatage permet de faciliter les filtres que vous souhaitez appliquer.

```
Protection départementale [PD-06] : Article 1
Protection nationale [PN] : Article 2
Liste rouge nationale [LRN] : Vulnérable
```

??? tip "Classification des codes Listes Rouges"
    Nous avons fait le choix de garder textuellement la catégorie de liste rouge, si le code doit apparaître dans la table, merci de nous le faire savoir à : `si@mercantour-parcnational.fr`.

    |Code|Description|
    |:--|:--|
    |CR|En danger critique|
    |CR*|On ne sait pas si l'espèce n'est pas éteinte ou disparue|
    |DD|Données insuffisantes|
    |EN|En danger|
    |EW|Eteint·e à l'état sauvage|
    |EX|Eteint·e (yc niveau mondial)|
    |LC|Préoccupation mineure|
    |NA|Non applicable|
    |NE|Non évaluée|
    |NT|Quasi menacé·e|
    |RE / RE?|Disparue au niveau régional / ?|
    |VU|Vulnérable|
	

### Filtres 

Les filtres en place sont des exemples, à remplacer selon vos besoins.

!!! info "Filtrer les observations selon les statuts des espèces"
    La couche « détail des observations geonature » est jointe à la table `statuts_protections_taxons` sur le champ `cd_ref`. Chaque observation affiche ainsi quatre champs supplémentaires : `protection`, `liste_rouge`, `reglementation` et `autres_statuts`. Ils sont plus précis que la colonne `protegee` (vrai / faux), qui regroupe tous les textes.

!!! tip "Les filtres sont appliqués à deux niveaux"
    Par l'outil de filtrage de la couche et dans la symbologie. Pensez à modifier les deux.


!!! question "Ecrire des filtres"
    La page des [tutos](../tutos/README.md) explique comment [filtrer une couche](../tutos/filtres.md), [sélectionner des entités](../tutos/selection.md) ou régler la [symbologie](../tutos/symbologie.md).


#### Changer le filtre de la couche « détail des observations geonature »

!!! warning "L'icône de filtre de la couche ne voit pas les champs joints"
    Si vous cherchez à modifier uniquement le filtre sur les observations, cliquez sur "non" lorsque QGIS vous demande de créer une couche virtuelle pour filtrer sur les champs joints :  

    ![](./img/filtrer_champs_joints.png)

    Réalisez ensuite le filtre souhaité sur les champs de **GeoNature** (autres que protection, liste_rouge, reglementation, autres).

Pour afficher toutes les observations d'Arthropodes, cliquez sur l'icône de filtre à côté de la couche et remplacez :
```sql
date_part('year', "date_max") = 2023
```
par :
```sql
"phylum" = 'Arthropoda'
```
Le filtre ne garde plus les observations de 2023, mais celles dont la colonne `phylum` vaut exactement `Arthropoda`.

#### Couche "Agrégation par maille, cd_ref et par an"
En l'état la couche est filtrée par année d'observation (annee)
```sql
annee = 2023
```
Elle est aussi filtrée au niveau de la symbologie  
```sql
Valeur : sum("n_obs",group_by:="maille")
```
 
qui permet de regrouper les valeurs des mailles superposées. Au moment du chargement est donc représenté le nombre d'observation par maille en 2023.
Les autres couches agrégées sont construites sur le même modèle. 


#### Filtrer selon les statuts

!!! warning "L'icône de filtre de la couche ne voit pas les champs joints"
    Pour filtrer sur un statut/protection depuis les observations, utilisez plutôt la [sélection par expression](../tutos/selection.md#selectionner-par-expression), ou le [filtre avancé de la table attributaire](../tutos/filtres.md#filtrer-depuis-la-table-attributaire) ou une [symbologie basée sur des règles](../tutos/symbologie.md#categorise-un-symbole-par-valeur).  
    Sinon, créer la couche virtuelle proposée par QGIS lorsque vous cliquez sur l'icône filtre, mais les champs se verront alors ajouter un préfixe "statuts_protections_taxons_..."   

    ![](./img/filtrer_champs_joints.png)

    Si vous souhaitez uniquement connaître les taxons concernés par une protection, utilisez directement la couche **statuts_protections_taxons**.

Quelques expressions pour la couche « détail des observations geonature » (en dehors du filtre) ou « statuts_protections_taxons » :

- les observations d'espèces protégées :
```sql
"protection" IS NOT NULL
```
- les espèces protégées dans les Alpes-Maritimes :
```sql
"protection" LIKE '%-06]%'
```
- les espèces en danger (critique ou non) / seulement en danger ou vulnérables sur une liste rouge :
```sql
liste_rouge ILIKE '% en danger%' -- ILIKE n'est pas sensible aux majuscules, LIKE oui
liste_rouge ILIKE '% vulnérable' OR liste_rouge ILIKE '% en danger' -- ajouter % après 'danger' si vous voulez les dangers critiques
```
- les espèces Natura 2000 ou concernées par un PNA :
```sql
"autres_statuts" ILIKE '%directive%' OR "autres_statuts" ILIKE '%plan national%'
```


### Limites à connaître

- Les statuts sont ceux de **l'espèce**, pas du lieu d'observation : une observation dans les Alpes-de-Haute-Provence peut afficher une protection départementale des Alpes-Maritimes (`[PD-06]`). Le suffixe du département permet de faire la différence.
- Les statuts ne sont que ceux du territoire du Parc : monde, Europe, France, région PACA, départements 04 et 06.
- Les sous-espèces ont leurs propres statuts : ceux de l'espèce ne leur sont pas reportés, et inversement.
- Les statuts reflètent la BDC Statuts au moment du dernier rafraîchissement : ce n'est pas une référence juridique.

Une demande ou un besoin sur cette jointure (un statut manquant, un autre territoire, un formalisme différent...) ? N'hésitez pas à le signaler : `si@mercantour-parcnational.fr`.


### La jointure des statuts

Elle est configurée dans les **propriétés** de la couche « détail des observations geonature » → onglet **Jointures** :

|Paramètre|Valeur|
|:--|:--|
|Couche jointe|`statuts_protections_taxons`|
|Champ de jointure|`cd_ref`|
|Champ cible|`cd_ref`|
|Champs joints|`protection`, `liste_rouge`, `reglementation`, `autres_statuts`, sans préfixe|

La table jointe est une vue matérialisée : elle se charge vite, mais ses données ne changent qu'après un rafraîchissement (voir [Mises à jour](../bd_pnm/geonature_synthese.md#mises-a-jour)). Le projet n'a pas besoin d'être modifié après un rafraîchissement.

