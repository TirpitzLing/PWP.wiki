# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---

:pencil2: *The table can have the following structure*

#### Database Models

##### Model: Users

Description: Represents registered users in the system, storing authentication details, diet preferences, and allergy information.

| **Name**       | **Type** | **Restrictions** | **Description**                           | **Characteristics**                                          | **Relations** |
| -------------- | -------- | ---------------- | ----------------------------------------- | ------------------------------------------------------------ | ------------- |
| id         | INTEGER  | -                | Unique identifier for the user.           | Primary Key, Auto-increment                                  | -             |
| username   | TEXT     | Max 64 chars     | The display name of the user.             | Unique, Not Null                                         | -             |
| pwd        | TEXT     | Max 128 chars    | The hashed password.                      | Not Null                                                     | -             |
| email      | TEXT     | Max 128 chars    | The user's contact email.                 | Unique, Not Null                                         | -             |
| created_at | DATETIME | -                | The timestamp when the user registered.   | Nullable                                                 | -             |
| allergies | TEXT | - | A text string listing specific allergies. | Nullable | - |

##### Model: Ingredients

Description: Represents individual food items and their nutritional values per unit.

| **Name** | **Type** | **Restrictions** | **Description**                         | **Characteristics**         | **Relations** |
| -------- | -------- | ---------------- | --------------------------------------- | --------------------------- | ------------- |
| id       | INTEGER  | -                | Unique identifier for the ingredient.   | Primary Key, Auto-increment | -             |
| name     | TEXT     | Max 64 chars     | The name of the ingredient.             | Not Null                    | -             |
| img_url  | TEXT     | Max 255 chars    | URL link to an image of the ingredient. | Nullable                    | -             |
| calories | REAL     | -                | Energy content.                         | Nullable                    | -             |
| carbs    | REAL     | -                | Carbohydrate content.                   | Nullable                    | -             |
| protein  | REAL     | -                | Protein content.                        | Nullable                    | -             |
| fat      | REAL     | -                | Fat content.                            | Nullable                    | -             |

##### Model: Recipes

Description: Represents cooking instructions created by users.

| **Name**        | **Type** | **Restrictions** | **Description**                            | **Characteristics**         | **Relations**         |
| --------------- | -------- | ---------------- | ------------------------------------------ | --------------------------- | --------------------- |
| id              | INTEGER  | -                | Unique identifier for the recipe.          | Primary Key, Auto-increment | -                     |
| title           | TEXT     | Max 128 chars    | The name of the dish.                      | Not Null                    | -                     |
| procedure       | TEXT     | -                | Full text/steps of cooking instructions.   | Nullable                    | -                     |
| created_at      | DATETIME | -                | The timestamp when the recipe was created. | Nullable                    | -                     |
| servings        | INTEGER  | -                | The number of people the recipe serves.    | Nullable                    | -                     |
| cuisine_type    | TEXT     | Max 64 chars     | The style or origin of the food.           | Nullable                    | -                     |
| created_by      | INTEGER  | -                | The ID of the user who created the recipe. | Foreign Key, Not Null       | References `users.id` |
| cooking_methods | TEXT     | -                | The cooking method of this recipe.         | Nullable                    | -                     |

##### Model: Recipe Ingredients

Description: A junction table that links Recipes and Ingredients, defining the quantity of each ingredient used in a specific recipe.

| **Name**      | **Type** | **Restrictions** | **Description**                            | **Characteristics**                | **Relations**               |
| ------------- | -------- | ---------------- | ------------------------------------------ | ---------------------------------- | --------------------------- |
| recipe_id     | INTEGER  | -                | The recipe being defined.                  | Composite Primary Key, Foreign Key | References `recipes.id`     |
| ingredient_id | INTEGER  | -                | The ingredient used in the recipe.         | Composite Primary Key, Foreign Key | References `ingredients.id` |
| amount        | REAL     | -                | The quantity of the ingredient.            | Nullable                           | -                           |
| unit          | TEXT     | Max 16 chars     | The unit of measurement (e.g., 'g', 'ml'). | Nullable                           | -                           |

##### Model: Save

Description: A join table representing recipes that have been bookmarked or saved by users.

| **Name**   | **Type** | **Restrictions** | **Description**                              | **Characteristics**                | **Relations**           |
| ---------- | -------- | ---------------- | -------------------------------------------- | ---------------------------------- | ----------------------- |
| user_id    | INTEGER  | -                | The user who saved the recipe.               | Composite Primary Key, Foreign Key | References `users.id`   |
| recipe_id  | INTEGER  | -                | The recipe that was saved.                   | Composite Primary Key, Foreign Key | References `recipes.id` |
| created_at | DATETIME | -                | The timestamp when the save action occurred. | -                                  | -                       |



:pencil2: *Do not forget to include a diagram presenting the relations*

![ER-diagram](uploads/ER-diagram-v2.png)

---

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

# Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

---

# Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Refine DB structure based on the feedback|All|2h|
|Develop script to generate `.db` based on the model design|Junxuan Ling|1h|
|Develop script to populate the database|Junxuan Ling|2h|
|Database design table|Tianyi Liu|2h|
|Readme.md|Anqi Zhou|2h|