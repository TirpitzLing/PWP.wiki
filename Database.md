# Database design

## Database Models

### Model: Users

Description: Represents registered users in the system, storing authentication details, diet preferences, and allergy information.

| **Name**       | **Type** | **Restrictions** | **Description**                           | **Characteristics**                                          | **Relations** |
| -------------- | -------- | ---------------- | ----------------------------------------- | ------------------------------------------------------------ | ------------- |
| id         | INTEGER  | -                | Unique identifier for the user.           | Primary Key, Auto-increment                                  | -             |
| username   | TEXT     | Max 64 chars     | The display name of the user.             | Unique, Not Null                                         | -             |
| pwd        | TEXT     | Max 128 chars    | The hashed password.                      | Not Null                                                     | -             |
| email      | TEXT     | Max 128 chars    | The user's contact email.                 | Unique, Not Null                                         | -             |
| created_at | DATETIME | -                | The timestamp when the user registered.   | Nullable                                                 | -             |
| allergies | TEXT | - | A text string listing specific allergies. | Nullable | - |

### Model: Ingredients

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

### Model: Recipes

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

### Model: Recipe Ingredients

Description: A junction table that links Recipes and Ingredients, defining the quantity of each ingredient used in a specific recipe.

| **Name**      | **Type** | **Restrictions** | **Description**                            | **Characteristics**                | **Relations**               |
| ------------- | -------- | ---------------- | ------------------------------------------ | ---------------------------------- | --------------------------- |
| recipe_id     | INTEGER  | -                | The recipe being defined.                  | Composite Primary Key, Foreign Key | References `recipes.id`     |
| ingredient_id | INTEGER  | -                | The ingredient used in the recipe.         | Composite Primary Key, Foreign Key | References `ingredients.id` |
| amount        | REAL     | -                | The quantity of the ingredient.            | Nullable                           | -                           |
| unit          | TEXT     | Max 16 chars     | The unit of measurement (e.g., 'g', 'ml'). | Nullable                           | -                           |

### Model: Save

Description: A join table representing recipes that have been bookmarked or saved by users.

| **Name**   | **Type** | **Restrictions** | **Description**                              | **Characteristics**                | **Relations**           |
| ---------- | -------- | ---------------- | -------------------------------------------- | ---------------------------------- | ----------------------- |
| user_id    | INTEGER  | -                | The user who saved the recipe.               | Composite Primary Key, Foreign Key | References `users.id`   |
| recipe_id  | INTEGER  | -                | The recipe that was saved.                   | Composite Primary Key, Foreign Key | References `recipes.id` |
| created_at | DATETIME | -                | The timestamp when the save action occurred. | -                                  | -                       |

## Diagram

Here's the ER-diagram of our database model.

![ER-diagram](uploads/ER-diagram-v2.png)

# Use of AI

No AI is used in this section.

# Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Refine DB structure based on the feedback|All|2h|
|Develop script to generate `.db` based on the model design|Junxuan Ling|1h|
|Develop script to populate the database|Junxuan Ling|1h|
|Database design table|Tianyi Liu|1h|
|Readme.md|Anqi Zhou|1h|