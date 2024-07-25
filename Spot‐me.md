Le chef d'oeuvre n'est pas un concours de start-up, ce n'est pas une innovation , ni un produit fini ni un MVP mais plutôt un **_PROTOTYPE_** !!!!!

# Projet "Spot-me"

Le projet **"Spot me"** permet de géolocaliser des évènements, des bons plans, des bonnes tables pour les partager avec une communauté.
L'application s'adresse au grand public et qui utilisera majoritairement son téléphone portable.
Cependant l'application sera utilisable avec un ordinateur de bureau.

## Principales fonctionnalités 
- Créer un compte (visiteur -> utilisateur non enregistré)
- S'authentifier (Anonyme -> utilisateur enregistré)
- Modifier son mot de passe (Spoteur -> enregistré)
- Ajouter des spots (Spoteur -> enregistré)
- Modifier des spots (Spoteur -> enregistré)
- Supprimer des spots (Spoteur -> enregistré)
- Consulter ses propres spots (Spoteur -> enregistré)
- Accéder aux spots des autres utilisateurs (tout le monde)
- Ajouter des spots en favoris (Spoteur -> enregistré)
- Retrouver ses spots favoris (Spoteur -> enregistré)

## Acteurs du projet (rôles) 
- Visiteur -> utilisateur non enregistré : un futur utilisateur qui n'a pas encore créer de compte
- Anonyme -> utilisateur enregistré : un utilisateur qui a créer son compte mais qui n'est pas authentifier
- Spoteur -> enregistré : un utilisateur qui est authentifié et qui partage ses spots

## Divers 
-  Persona : utilisateur idéal avec son identité, culture, objectifs et ses frustrations ( en quoi cette application va l'aider à mieux vivre)
- Benchmark, SWOT, MOSCOW
- Gestion de projet
- A partir du moment où des fonctionnalités sont détaillées on peut faire le maquettage, charte graphique( couleurs, iconographie, polices)

## Conception et modélisation de la base de données 

### Dictionnaire des données
#### Entité : spot
| Attribut      | Type    | Longueur/Précision | Obligatoire | Exemple                     |
|:-------------:|:-------:|:------------------:|:-----------:|:---------------------------:|
| **Nom**       | Texte   | 200                | Oui         | Bowling des Dunes           |
| Description   | Texte   | 2000               | Non         | Un super Bowling en famille |
| Image         | Texte   | 41                 | Non         | dhgf-qsjbjqkfvk-fjqdbqd.jpg |
| **Latitude**  | Décimal | 9,6 -> not sure    | Oui         | 48.8622725                  |
| **Longitude** | Texte   | 9,6 -> not sure    | Oui         | 2.287592                    |


### Modèle Conceptuel des Données (MCD)
![mcd](https://github.com/Sabrina-Dubois/spot-me/assets/153926122/90638d09-6eb1-41db-b2b5-2f89f5644389)
<img width="827" alt="Capture d’écran 2024-07-25 à 14 22 30" src="https://github.com/user-attachments/assets/f7f85d89-1c20-4c60-b08a-c978c8fd0736">



### Modèle Logique des Données (MLD)
![mld_r](https://github.com/Sabrina-Dubois/spot-me/assets/153926122/4c4fc0fe-7ac3-4e61-863b-622cd5e28709)
<img width="806" alt="Capture d’écran 2024-07-25 à 14 22 45" src="https://github.com/user-attachments/assets/3532a16a-6e1b-4290-89ee-59b9d3221d43">

### Modèle Physique des Données (MPD)

```sql

CREATE TABLE t_categories(
   category_name VARCHAR(100),
   CONSTRAINT t_categories_pkey PRIMARY KEY(category_name)
);

CREATE TABLE t_spots(
   spot_name VARCHAR(200),
   spot_lat DECIMAL(9,6),
   spot_lng DECIMAL(9,6),
   spot_desc VARCHAR(2000),
   spot_img VARCHAR(41),
   category_name VARCHAR(100),
   CONSTRAINT t_spots_pkey PRIMARY KEY(spot_name, spot_lat, spot_lng),
   CONSTRAINT t_spots_categories_fkey FOREIGN KEY(category_name) REFERENCES t_categories(category_name)
);

```
## Implémentation de la base de données

### Script DDL de mise en place de la base de données

```sql
DROP TABLE IF EXISTS t_spots;
DROP TABLE IF EXISTS t_categories;


CREATE TABLE t_categories(
   id_category INT GENERATED ALWAYS AS IDENTITY, -- SMALL/BIG
   category_name VARCHAR(100) NOT NULL,
   CONSTRAINT t_id_categories_pkey PRIMARY KEY(id_category),
   CONSTRAINT t_categories_ukey UNIQUE(category_name) 
);

CREATE TABLE t_spots(
   id_spot INT GENERATED ALWAYS AS IDENTITY, -- SMALL/BIG
   spot_name VARCHAR(200),
   spot_lat DECIMAL(9,6),
   spot_lng DECIMAL(9,6),
   spot_desc VARCHAR(2000),
   spot_img VARCHAR(41),
   spot_category_id INT,
   CONSTRAINT t_id_spots_pkey PRIMARY KEY(id_spot),
   CONSTRAINT t_spots_ukey UNIQUE(spot_name, spot_lat, spot_lng),
   CONSTRAINT t_spots_categories_fkey 
       FOREIGN KEY(spot_category_id) 
       REFERENCES t_categories(id_category)
   
);
```

### Script DML d'initialisation des données

```sql
DELETE FROM t_spots;
INSERT INTO t_spots (spot_name, spot_lat, spot_lng, spot_desc) VALUES
	('Le Social bar', 48.8418037, 2.3755198, 'Bar conviale' );
```