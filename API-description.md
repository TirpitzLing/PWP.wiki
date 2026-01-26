# RESTful API description

## Overview

As international students, we are often eager to eat "hometown" dishes that are affordable and delicious, and we struggle to figure out what to eat everyday. We are not satisfied with the current situation, and we are not skilled in cooking, so we decided to create the Daily Bowl Management System (DBMS) to improve this. We would like to provide a service for users who want to improve their cooking skills, document their personal recipe collections, and manage their dietary habits efficiently.

The DBMS API manages the database of recipes, user profiles, and nutritional information. It exposes the interface that allows different types of client to create, and modify cooking data in proper transparency.

This API should exist as a part of an online personal diet or lifestyle management system. For example, both an app aimed at helping people get a healthier lifestyle and an app focused on the recording and sharing of personal recipes could make use of this API.

## Main concepts and relations

The API allows users to manage and share the content of recipes, the system contains a list of **users**, **recipes**, **ingredients** and **meal plans**.

- **_Recipe_**: Each recipe contains a _title_, a detailed _cooking procedure_, the _cooking method_, the _cuisine type_ and the number of _servings_.
  - A recipe serves as the **container** for ingredients. Each recipe may have 1 or more ingredients, and each recipe will belong to 1 user.
  - For each ingredient included in a recipe, the system records the exact amount and its unit.
  - Each recipe can be marked as saved by all users.
- **_Ingredients_**: Each ingredient includes a _name_, _image link_ of the ingredients, _type_(vegetable, meat etc.), and _season_(if applicable, referring to the seasonality of this ingredient, for example the seasonality of watermelon is in season from July to September). Other than that, the ingredients also include detailed _nutrition information_, such as calories, carbohydrates, protein and fat.
  - Each ingredient can exist independently without recipes.
  - Ingredients can be liked or disliked by users.
- **_Users_**: Each user can **create** recipes and **view** recipes created by others.  
  A user can create multiple recipes and has a profile containing basic security information(_user name, password, email address and account created time_) and a list of specific preferences(_diet type, allergies_).
  - Users can perform the following activities in the system: **create recipes, mark other users' recipes as saved recipes and maintain a list of preferred and disliked ingredients** as part of their ingredient preferences.
- **_Meal Plans_**: The system allows users to plan their meals in advance.
  - Each meal plan belongs to 1 user, and a user can **create** multiple meal plans for specific dates and specific recipes to each plan.
  - Each meal plan includes _a list of recipes_ that the user intends to cook on _a given date_, enabling efficient and organized meals planning.

The entities and the relations between them are illustrated as below:

![ER-diagram](uploads/ER-diagram.png)

## API consumers

**Client**: Daily Bowl Management System Dashboard / Command Line

The DBMS is a service designed for users to manage their recipe and daily diet. It allows users to create their own recipes, update their allergies and preferences.

How to use: Users can send POST requests to /recipes to submit new dish ideas. The body of these requests includes the recipe title, procedure, cooking_method, servings, cuisine, and ingredient references. The client also utilizes GET requests to /recipes to fetch and display all recipes created. When the client updates profile to set own allergies, the client sends PUT request to /users/{id}/allergies; When the client wants to set preferred ingredients, which sends POST requests to /users/{id}/preferences/ingredirents/{id}.

**Auxiliary Service**

Nutrition Report Generator  
This is a background service that automatically generates a downloadable PDF report summarizing the nutritional value of a user's meal plan.

How to use: The service sends a GET request to /users/{id}/meal-plans to retrieve the list of recipes planned for the selected range. It queries all ingredients in the recipes and makes GET requests to /ingredients/{id}/calories, /ingredients/{id}/carbs, /ingredients/{id}/protein, and /ingredients/{id}/fat to pull nutrition data. It calculates the total intake, and generates a PDF file.

## Related work

A similar API is Spoonacular: [https://spoonacular.com/food-api/docs](https://spoonacular.com/food-api/docs) .

The functionality provided by the API includes:

- **Recipes**
  - CRUD of recipes

  - Get other recipes
    - Get Similar Recipes given a recipe

    - Get Random Recipes

  - Autocomplete Recipe Search

  - Get Analyzed Recipe Instructions

  - Extract Recipe from Website

  - Estimate Nutrition by Dish Name/from Image

  - Analyze Recipe
    - Analyze/Summarize Recipe

    - Analyze Recipe Instructions

    - Classify Cuisine

    - Analyze a Recipe Search Query

- **Ingredients**
  - CRUD of ingredients

  - Amount
    - Compute Ingredient Amount

    - Convert Amounts

  - Parse Ingredients

  - Compute Glycemic Load

  - Autocomplete Ingredient Search

  - Get Ingredient Substitutes (by ID)

- **Products**
  - CRUD of products

  - Grocery Products Overview

  - Get Comparable Products

  - Autocomplete Product Search

  - Classify Grocery Product

  - Map Ingredients to Grocery Products

- **Menu Items** allows users to get suitable cuisines on the restaurant menus
  - Get Menu Item Information

  - Autocomplete Menu Item Search

- **Meal Planning**
  - CRUD of Meal Plans, Meal Plan Templates, Shopping List

  - Search Custom Foods

  - Connect user of the developer's app to the same user using the API

- **Wine** classifies wines and provides functionalities like dish pairing for wine.

- **Misc** provides some auxiliary services other than CRUDs, such as global search(instead of single-table search) and detect food in text(NLP-based feature)

- **Guides** provided to explain to the developers how to use the API in detail

- **Widgets** provided to accelerate client development

- Create Recipe Card

- Get Recipe Card

This is a REST API.

1. It's resource oriented, for example: [https://api.spoonacular.com/recipes/{id}/information](https://api.spoonacular.com/recipes/{id}/information), every recipe has a unique url.
2. It strictly follows HTTP semantics.
   1. For querying, the url uses `GET` [https://spoonacular.com/food-api/docs\#Get-Recipe-Information](https://spoonacular.com/food-api/docs#Get-Recipe-Information)
   2. For deleting, the url uses `DELETE` [https://spoonacular.com/food-api/docs\#Clear-Meal-Plan-Day](https://spoonacular.com/food-api/docs#Clear-Meal-Plan-Day)
   3. For creating, the url uses `POST` [https://spoonacular.com/food-api/docs\#Add-to-Meal-Plan](https://spoonacular.com/food-api/docs#Add-to-Meal-Plan)
3. Its response is in JSON format.

An example client using this API is Carbmanager ([https://spoonacular.com/food-api/apps](https://spoonacular.com/food-api/apps)), which aims to promote a low carb lifestyle. It gets information about the nutrition composition of food and shows it to their users, helping users take in healthier meals.

# Use of AI

[dbdiagram.io](http://dbdiagram.io) was used to create the ER graph, Gemini helped with the unfamiliar grammar of the DBML.

# Resources allocation

|                  Task                   |               Student               | Estimated time |
| :-------------------------------------: | :---------------------------------: | :------------: |
|           Idea Communication            | Anqi Zhou, Junxuan Ling, Tianyi Liu |       3h       |
|           ER-Diagram Drawing            | Anqi Zhou, Junxuan Ling, Tianyi Liu |       2h       |
|        API Overview Doc Section         | Anqi Zhou, Junxuan Ling, Tianyi Liu |       3h       |
| Main Concepts and Relations Doc Section |             Tianyi Liu              |       2h       |
|        API Consumers Doc Section        |            Junxuan Ling             |       2h       |
|        Related Work Doc Section         |              Anqi Zhou              |       2h       |
