# RESTful API description

## Overview

Many people, especially international students living abroad, are eager to eat "hometown" dishes that are affordable and delicious, and struggle to figure out what to eat everyday. At the same time, home cooking skills and recipe management are often limited. The Daily Bowl Management System (DBMS) was created to improve this. The system provides a service for users who want to improve their cooking skills, manage their personal recipes and their dietary data efficiently.

The DBMS API is responsible for storing and managing recipes, user profiles, and nutritional information. It exposes the interface that allows different types of client to create, view and modify cooking-related data in proper transparency.

This API is intended to function as a part of an online personal diet or lifestyle management system. For example, a health-aimed app focused on helping people get a healthier lifestyle or a recipe sharing platform focused on the sharing of personal recipes could rely on this DBMS API handling recipe data, nutritional information.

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

How to use: Users can send requests to submit new recipes. The body of these requests includes the recipe title, procedure, cooking_method, servings, cuisine, and ingredient references. The client also utilizes requests to fetch and display all recipes created. The client sends requests to update the profile to set allergies; the same action required when the client wants to set preferred ingredients.

**Auxiliary Service**: Nutrition Report Generator

This is a background service that automatically generates a downloadable PDF report summarizing the nutritional value of a user's meal plan.

How to use: The service sends a request to retrieve the list of recipes planned for the selected range. It queries all ingredients in the recipes and makes requests to pull nutrition data(calories, carbs, protein, fat). It calculates the total intake, and generates a PDF file. 

## Related work

A similar API is Spoonacular: [https://spoonacular.com/food-api/docs](https://spoonacular.com/food-api/docs) .

### Functionality

The functionality provided by the API includes:

- **Recipes**
  - Get recipes with different params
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
  - Get ingredients
  - Amount
    - Compute Ingredient Amount
    - Convert Amounts
  - Parse Ingredients
  - Compute Glycemic Load
  - Autocomplete Ingredient Search
  - Get Ingredient Substitutes (by ID)
- **Products**
  - Get products
  - Grocery Products Overview
  - Get Comparable Products
  - Autocomplete Product Search
  - Classify Grocery Product
  - Map Ingredients to Grocery Products
- **Menu Items** allows users to get suitable cuisines on the restaurant menus
  - Get Menu Item Information
  - Autocomplete Menu Item Search
- **Meal Planning**
  - Meal plan
    - Get meal plan, clear meal plan, generate meal plan
    - Add recipes/products to and delete recipes/products from meal plans
  
  - Add, get and delete Meal Plan Templates
  - Shopping List
    - Get Shopping List
    - Add, get and delete items in Shopping List
    - Generate shopping list based on meal plan of a given period
  
  - Connect user of the developer's app to the same user using the API
  
- **Wine** classifies wines and provides functionalities like dish pairing for wine.
- **Misc** provides some auxiliary services other than queries, such as global search(instead of single-table search) and detect food in text(NLP-based feature)
- **Guides** provided to explain to the developers how to use the API in detail
- **Widgets** provided to accelerate client development
- Create Recipe Card
- Get Recipe Card

### RESTful API or not

This is not a pure REST API.

#### Resource oriented?

It's mostly resource oriented. When it comes to reading the content of a recipe, every recipe has a unique url and the url contains nouns only.: [https://api.spoonacular.com/recipes/{id}/information](https://api.spoonacular.com/recipes/{id}/information). 

However, in urls such as **Search recipes**, it contains verbs. An example would be https://api.spoonacular.com/recipes/complexSearch?query=pasta&maxFat=25&number=2. A strict RESTful url providing the same functionality shoule be https://api.spoonacular.com/recipes?query=pasta&maxFat=25&number=2.

#### HTTP semantics?

It strictly follows HTTP semantics.

1. For querying, the API uses `GET`, e.g. [https://spoonacular.com/food-api/docs\#Get-Recipe-Information](https://spoonacular.com/food-api/docs#Get-Recipe-Information)
2. For deleting, the API uses `DELETE`, e.g. [https://spoonacular.com/food-api/docs\#Clear-Meal-Plan-Day](https://spoonacular.com/food-api/docs#Clear-Meal-Plan-Day)
3. For creating, the API uses `POST`, e.g. [https://spoonacular.com/food-api/docs\#Add-to-Meal-Plan](https://spoonacular.com/food-api/docs#Add-to-Meal-Plan)
4. The `PUT` method is not implemented because resources such as recipes and products are provided as read-only. For the shopping list, the API treats modifications as record additions and deletions rather than resource updates. Therefore, the **update** of the shopping list is implemented using `POST`(add) and `DELETE`.

The response is in JSON-format, supported by detailed examples. Although the documentation does not mention the status code, our validation on their [online testing site](https://www.postman.com/spoonacular-api) indicates their compliance with RESTful conventions. 

1. Trying to use the API without an API key results in a `401 unauthorized`. 
   <img src="uploads/image-20260206141424357.png" alt="image-20260206141424357" style="zoom: 25%;" />
2. The use of the key and a proper param leads to a `200 OK`. 
   <img src="uploads/image-20260206141904408.png" alt="image-20260206141904408" style="zoom: 25%;" />
3. An impossible id results in a `404 Not Found`.
   <img src="uploads/image-20260206142154107.png" alt="image-20260206142154107" style="zoom: 25%;" />

#### Statelessness?

After a successful request, another one without an API key still results in a `401 unauthorized`, indicating statelessness.

### Example client

An example client using this API is [Carbmanager](https://spoonacular.com/food-api/apps), which aims to promote a low carb lifestyle. 

- It utilizes the nutrition composition of food and recipes that Spoonacular provides to support their low-carb food planner. It also uses meal-planning and shopping list features from the API.
- It offers more than only reading recipes from Spoonacular. It also supports custom food and recipes. Moreover, it includes features such as water-drinking reminder, daily step measurement and social support, all to help users build a healthier lifestyle.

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
