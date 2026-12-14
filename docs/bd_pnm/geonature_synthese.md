# geonature_synthese 

Ce schéma met à disposition les **observations naturalistes de la base GeoNature**, prêtes à l'emploi pour l'analyse et la cartographie. Chaque observation est complétée par les attributs taxonomiques de TaxRef et par la maille de 1 km qui la contient, ainsi que par les zones remarquables du Parc national du Mercantour.

Les observations sont disponibles en détail, ou agrégées par maille, par année et par groupe INPN 1-2.   
Le schéma contient aussi la notion de patrimonialité et protection de chaque taxon observé, ainsi que la liste détaillée des statuts et protections de chaque taxon.

Deux notions sont au centre du schéma :

- le **`cd_ref`** : l'identifiant de référence du taxon dans TaxRef. Le `cd_nom`, lui, identifie un nom scientifique qui peut être un synonyme du `cd_ref`;
- la **maille** : le carré de 1 km de la grille `limites.grid` dans lequel tombe l'observation.


___ 
## Projets Qgis associés
Vous trouverez la documentation des projets [ici](../projets_qgis/geonature_synthese.md).

___ 

## Descriptions des vues et colonnes remarquables

!!! tip "Précisions apportées sur certaines vues sous le tableau."
    Le tableau permet de donner plus de contexte à chaque vue stockée dans le schéma.  
    Les tables non-mentionnées dans ce recap sont des tables de travail pour les admins.



|Nom|Une ligne par ...|Description|
|:--:|:--:|:--|
|detail|observation géoréférencée|Toutes les observations localisées précisément, complétées par TaxRef et par les propriétés de la maille. **Couche principale du projet.**|
|vm_observations_rattachees|observation rattachée|Les observations dont on ne connaît que la zone (commune, maille, site...), avec la géométrie et le nom de cette zone. Elles n'entrent dans aucune agrégation.|
|agregation_maille_an|maille, taxon et année|Nombre d'observations de chaque taxon par maille et par année de début d'observation. Seules les observations qui se déroulent sur une seule année sont conservées.|
|agregation_groupe**X**_inpn_maille|maille et groupe INPN|Nombre d'observations par maille et par groupe INPN 1-2.|
|nombre_taxons_maille_1k|maille|Nombre de taxons différents observés (richesse spécifique) par maille de 1 km|
|taxon_patrimonial_protege|taxon (`cd_ref`)|Les taxons patrimoniaux ou protégés (oui / non).|
|statuts_protections_taxons|taxon (`cd_ref`)|Les statuts et protections de chaque taxon sur le territoire du Parc (monde, Europe, France, PACA, départements 04 et 06), issus de la BDC Statuts de l'INPN. Jointe à `detail` dans le [projet QGIS](../projets_qgis/geonature_synthese.md).|
|taxon_peu_present|plante peu observée|Les plantes observées strictement moins de 11 fois depuis 2010 dans `detail`.|




### detail 

Toutes les observations **géoréférencées** dont la géométrie est assez précise pour être placée dans une maille de 1 km :

- un point ;
- une ligne de moins de 600 m ;
- un polygone de moins de 60 ha.

Les observations plus étendues (un grand polygone, un long transect) sont exclues, car on ne peut pas dire dans quelle maille elles se trouvent.

Chaque observation est représentée par **un point**, le centre (centroïde) de sa géométrie d'origine, et rattachée à **une seule maille**, celle qui contient ce point. Une observation n'est donc jamais comptée deux fois dans les agrégations.

!!! info "Observations localisées et observations rattachées"
    Dans GeoNature, une observation est soit **géoréférencée** (le lieu a été pointé ou dessiné), soit **rattachée** à une zone (une commune, une maille, un site...) quand le lieu exact n'est pas connu ou pas diffusé. Le schéma les sépare :

    - `detail` contient les observations géoréférencées et précises ;
    - `vm_observations_rattachees` contient les observations rattachées.

    Pour un inventaire complet d'une espèce sur un lieu, il faut consulter les deux.

Pour en savoir plus sur la notion de patrimonialité et protection associée à chaque observation   
[:octicons-arrow-right-24: `taxon_patrimonial_protege`](#taxon_patrimonial_protege).

### vm_observations_rattachees

Les observations **rattachées** à une zone plutôt que pointées : par exemple une donnée ancienne connue seulement à la commune, ou une donnée sensible dont seule la maille est diffusée. Leur géométrie est généralement celle de la zone, et les colonnes `area_type`, `area_name` et `area_code` disent de quelle zone il s'agit.

Ces observations n'ont pas de maille de 1 km et n'entrent dans aucune agrégation par maille.


### taxon_patrimonial_protege

La liste des taxons patrimoniaux ou protégés, avec deux colonnes vrai / faux. C'est cette table qui alimente les colonnes `patrimoniale` et `protegee` des observations.

- **Patrimonial** : le taxon a été déclaré patrimonial par le Parc dans TaxHub (attribut « patrimonial ») → un script permet de mettre à jour cet attribut (==à retrouver==), sinon modification manuelle depuis TaxHub dans GeoNature (voir la note ci-dessous).
- **Protégé** : le taxon a **au moins un** statut de **protection** dans la BDC Statuts (`taxonomie.bdc_statut`), parmi les textes activés dans TaxHub, quel que soit le territoire ou le type de protection. Pour savoir quelles protections s'appliquent dans le Parc, utilisez la vue `statuts_protections_taxons`.

Les valeurs dans ces deux colonnes ne sont jamais vide : vrai ou faux.

??? info "En langage SQL"
    `protegee = vrai` s'il existe au moins une ligne `regroupement_type = 'Protection'` dans `taxonomie.v_bdc_status` pour le taxon concerné.  
    Pas de filtre sur le territoire concernant la protection.

??? tip "Modifier l'attribut 'patrimonial' dans GeoNature"
    Si vous disposez des droits pour le faire, rdv dans l'onglet ++"Admin"++ sur le site GeoNature ou directement ++"TaxHub"++ → ++"TaxRef"++ → éditer le taxon souhaité → modiifer l'attribut "patrimonial"  

    ![](./img/attributs_taxref.png)
    
    La gestion des attributs se trouve dans l'onglet ++"Admin"++ sur le site GeoNature ou directement ++"TaxHub"++ → ++"Attributs"++ 

    ![](./img/admin_attributs_taxref.png)

### statuts_protections_taxons

Cette table liste de manière **détaillée** les statuts et protections pour chaque taxon dont il existe au moins un statut/protection **sur le territoire du Parc** : monde, Europe, France, région PACA et départements des Alpes-de-Haute-Provence (04) et des Alpes-Maritimes (06).  
Les statuts viennent de la BDC Statuts de l'INPN, le référentiel national des statuts des espèces (`taxonomie.bdc_statut`).

Les statuts/protections sont répartis en quatre colonnes. Un taxon absent de la table n'a aucun statut ou protection sur **ce territoire**. Dans le [projet QGIS](../projets_qgis/geonature_synthese.md), cette table est jointe aux observations pour pouvoir les filtrer selon leurs statuts.

Chaque colonne liste un statut par ligne, par ordre alphabétique, au format `Libellé [CODE] : valeur`. Pour les statuts départementaux, le numéro du département suit le code, pour savoir où le statut s'applique :

```
Protection départementale [PD-06] : Article 1
Protection nationale [PN] : Article 2
Liste rouge nationale [LRN] : Vulnérable
```


| Nom de la colonne | Type | Description |
| :--- | :---: | :--- |
| cd_ref | int | Taxon (une seule ligne par taxon). **Clé de jointure** avec les observations. |
| nom_valide, nom_vern, regne... group2_inpn | varchar | Noms et classification du taxon issus du TaxRef |
| protection | text | Protections nationale [PN] <br> Régionale - PACA [PR] <br> Départementales - 04/06 [PD] |
| liste_rouge | text | Listes rouges mondiale [LRM] <br> Européenne [LRE] <br> Nationale [LRN] <br> Régionale - PACA [LRR] <br> Avec la catégorie UICN : préoccupation mineure, quasi menacée, vulnérable, en danger, en danger critique, données insuffisantes... |
| reglementation | text | Réglementations départementales (04 et 06) et nationales (interdiction d'introduction, lutte contre certaines espèces...) |
| autres_statuts | text | Tous les autres statuts : Natura 2000, PNA, conventions internationales, priorité d'action publique, SCAP, sensibilité, ZNIEFF... |


!!! tip "Classification des codes Listes Rouges"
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

!!! note "Une aide, pas une référence juridique"
    Les statuts reflètent la BDC Statuts au moment de la dernière mise à jour. Pour un avis réglementaire, vérifiez le texte officiel.

___ 

## Exemple de requêtes / filtres

 Les observations d'espèces protégées dans le Parc, avec le détail de leurs statuts :

=== "PostgreSQL"

    ```postgreSQL
    SELECT d.id_synthese, d.nom_valide, d.date_min, s.protection
    FROM geonature_synthese.detail d
    JOIN geonature_synthese.statuts_protections_taxons s ON s.cd_ref = d.cd_ref
    WHERE s.protection IS NOT NULL;
    ```

=== "Filtre QGIS"
    ```postgreSQL
    "protection" IS NOT NULL
    ```

Tous les taxons concernés par une liste rouge nationale & catégorisé dans "Vulnérable" : 

=== "PostgreSQL"
    ```postgreSQL
    SELECT s.cd_ref, s.liste_rouge
    FROM geonature_synthese.statuts_protections_taxons s 
    WHERE s.liste_rouge LIKE '%LRN%' and s.liste_rouge ILIKE '%vulnérable%';
    ```

=== "Filtre QGIS"
     ```postgreSQL
     "liste_rouge" LIKE '%LRN%' AND "liste_rouge" ILIKE '%vulnérable%'
     ```

Toutes les observations d'une espèce sur une commune, localisées et rattachées :

```postgreSQL
SELECT id_synthese, date_min, 'localisée' AS type
FROM geonature_synthese.detail d
JOIN ref_geo.l_areas a ON a.area_code = '06088' AND ST_Intersects(a.geom, d.geom)
WHERE d.cd_ref = 60015
UNION ALL
SELECT id_synthese, date_min, 'rattachée'
FROM geonature_synthese.vm_observations_rattachees
WHERE cd_ref = 60015 AND area_code = '06088';
```
_Remplacez `60015` par le `cd_ref` de l'espèce et `06088` par le code INSEE de la commune. Vérifiez que `ref_geo.l_areas` est dans la même projection que `detail` (2154)._




_____
> La suite de la documentation est dédiée aux utilisateurs avancés et la maintenance

## Dépendances

```
gn_synthese.synthese + limites.grid
  └─ observation_taxonomie_grille (vue matérialisée : observation → maille)
       └─ detail (vue matérialisée)
            ├─ agregation_maille_an, agregation_groupe1/2_inpn_maille
            ├─ nombre_taxons_maille_1k (+ limites.maille1k)
            └─ taxon_peu_present

gn_synthese.synthese_avec_partenaires
  ├─ detail
  └─ vm_observations_rattachees (+ ref_geo pour les zones)

taxonomie : cor_taxon_attribut, bib_attributs (TaxHub) + v_bdc_status
  └─ taxon_patrimonial_protege → detail, vm_observations_rattachees

taxonomie.bdc_statut + taxonomie TaxRef
  └─ statuts_protections_taxons (indépendante des observations)
```
 
### observation_taxonomie_grille

Vue matérialisée intermédiaire, non destinée aux utilisateurs. Elle fait le lien observation → taxon → maille, et c'est elle qui décide quelles observations entrent dans `detail`. Une observation est retenue si :

- son type d'information géographique est « Géoréférencement » (code `TYP_INF_GEO` = 1) ;
- `ST_Area(the_geom_local) < 600000` (60 ha) et `ST_Length(the_geom_local) < 600` (600 m). Pour un point, les deux valent 0. Pour un polygone, `ST_Length` vaut 0 : seule la surface compte. Pour une ligne, seule la longueur compte ;
- le centroïde de sa géométrie est dans une maille de `limites.grid` (`ST_Within`), avec x et y strictement inférieurs au maximum de la maille.

Elle part de `gn_synthese.synthese`, alors que `detail` lit ensuite les attributs dans `gn_synthese.synthese_avec_partenaires` (`LEFT JOIN` sur `id_synthese`).

!!! note "Pistes de débogage"
    - **Une observation manque dans `detail`** : vérifier son type d'information géographique, la taille de sa géométrie, et que son centroïde tombe dans l'emprise de `limites.grid`.
    - **Points situés exactement sur une limite de maille** : `ST_Within` est faux pour un point sur la limite d'un polygone. Ces observations ne tombent dans aucune maille et sont donc absentes de `detail`. Les conditions sur x et y maximum n'ont alors pas d'effet. Pour les garder, il faudrait remplacer `ST_Within` par `ST_Intersects`, en conservant les conditions sur x et y maximum pour ne garder qu'une maille.
    - **Lignes de `detail` sans taxonomie ni attributs** : l'observation est dans `synthese` mais pas dans `synthese_avec_partenaires`, ou son `cd_nom` est absent de `vm_taxref_`.


### detail et vm_observations_rattachees

Elles assemblent :

- les attributs de l'observation (`synthese_avec_partenaires`) ;
- la taxonomie, depuis `taxonomie.vm_taxref` jointe sur `cd_nom` ;
- la patrimonialité et la protection, depuis `taxon_patrimonial_protege` jointe sur `cd_ref` (`COALESCE(..., false)`, d'où des colonnes jamais vides) ;
- les libellés des nomenclatures, par `ref_nomenclatures.get_nomenclature_label()`.

`detail` ajoute les propriétés de la maille (`limites.grid`). `vm_observations_rattachees` filtre sur le type d'information géographique « Rattachement » (code 2) et récupère la zone avec `ref_geo.get_area_type_name()` et `ref_geo.get_area_info()`.

### taxon_patrimonial_protege

Elle fait l'union (`FULL JOIN`) de deux listes de `cd_ref` :

- **patrimoniaux** : `cor_taxon_attribut` + `bib_attributs`, avec `nom_attribut = 'patrimonial'` et `valeur_attribut = 'oui'` ;
- **protégés** : au moins une ligne `regroupement_type = 'Protection'` dans `v_bdc_status`.

`v_bdc_status` est la vue de TaxHub qui ne montre que les textes de la BDC Statuts activés dans TaxHub : le périmètre de `protegee` dépend donc de ce paramétrage.

### statuts_protections_taxons

1. **Filtrer** les lignes de `taxonomie.bdc_statut` sur le territoire :
    - libellé contenant « départemental » et `cd_sig` finissant par 04 ou 06 ;
    - ou libellé contenant « régional » et `cd_sig = 'INSEER93'` (PACA) ;
    - ou `cd_sig` contenant `FR` (FRA/FR), ou égal à `WORLD` ou `EUROPE`.
2. **Classer** chaque ligne selon `regroupement_type` : Protection, Liste rouge, Réglementation, ou « autres » pour toutes les autres valeurs.
3. **Regrouper** par `cd_ref` avec `string_agg(DISTINCT ...)`, qui retire les doublons et trie les statuts par ordre alphabétique.
4. **Joindre** TaxRef sur taxref.cd_nom = cd_ref`, ce qui ne ramène que la ligne du nom valide.

!!! note "À vérifier à chaque nouvelle version de la BDC Statuts"
    - Les statuts départementaux et régionaux sont repérés par les mots « départemental » et « régional » dans `lb_type_statut`. Un statut dont le libellé ne contient pas ces mots passe par la règle nationale et peut être exclu.
    - Le code `INSEER93` doit toujours correspondre à PACA.
    - Les valeurs `Protection`, `Liste rouge` et `Réglementation` de `regroupement_type` doivent rester identiques, sinon les statuts basculent dans `autres_statuts`.
    - Les sous-espèces ont leur propre `cd_ref` : leurs statuts ne sont pas reportés sur l'espèce, et inversement.


___

## Mises à jour

`statuts_protections_taxons` ne dépend que de TaxRef et de la BDC Statuts : il suffit de la rafraîchir après leur mise à jour. 
```postgreSQL
REFRESH MATERIALIZED VIEW geonature_synthese.statuts_protections_taxons;
```

==Règles de mises à jour sur `detail` à documenter.==


!!! warning "Droits d'accès"
    Une vue supprimée puis recréée perd ses droits : redonner `SELECT` au rôle de lecture utilisé par QGIS.


