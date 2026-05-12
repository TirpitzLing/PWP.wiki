**Chapter summary**

In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. In addition, must create an auxiliary service that interacts with your API (and possibly the client). More information in Exercise 4.

### CHAPTER GOALS

- Learn how to use APIs
- Implement a client that uses the project API
- Implement an auxiliary service that interacts with your API

---

✔     **Chapter evaluation (max 25 points)**

You can get a maximum of 25 points after completing this section. You can check more detailed assessment criteria in the Lovelace return box for Deadline 5.

---

# RESTful Client

## Client application description

### Overview

📑  **Content that must be included in the section**

You must provide a description of the application. You must clarify which are the goals of the application and why a user would like to use this application. **You must also state what is the functionality provided by the RESTful API used by this application.**

---

The Daily Bowl client is a cross-platform mobile application built with Flutter that serves as the frontend for the Daily Bowl Management System (DBMS) RESTful API. The application provides users with a complete recipe discovery, creation, and management experience centered around food and nutrition.

The main goal of this app is to bring our backend API to life. Instead of just testing the database with generic technical tools, this app was built to prove that our system can smoothly handle real-world, everyday user actions.

People would use this app because it acts as a smart, personal digital cookbook. Whether you want to browse for dinner ideas by cuisine type, write down and edit your own secret family recipes with exact ingredients, or keep track of your food allergies and daily nutrition, this app has you covered. It's also designed specifically for mobile phones, meaning it feels fast, saves your favorite recipes instantly, and remembers your preferences without making you wait for things to load.

**Functionality Provided by the RESTful API**
Behind the scenes, the RESTful API does all the heavy lifting to make the app work. Its main functionalities include:

- **Discover** recipes by category or search, with nutritional breakdowns and allergy warnings

- **Create and manage** personal recipes with ingredients, step-by-step instructions, and photos
- **Save** favorite recipes to a personal collection and track which ones have been cooked
- **Monitor** dietary health through a weekly nutrition report and activity heatmap
- **Customize** dietary preferences by managing allergy profiles

### API Resources and Methods Accessed by the Client

| Resource | Endpoint | Methods Used | Purpose in the Client |
|---|---|---|---|
| Token | `/api/tokens/` | `POST`, `DELETE` | Login (create session token); Logout (revoke token) |
| UserCollection | `/api/users/` | `GET`, `POST` | List all users for display-name resolution; Register a new account |
| UserItem | `/api/users/{id}/` | `GET`, `PUT` | Fetch user profile and allergy data; Update name, email, password, or allergies |
| UserRecipeCollection | `/api/users/{id}/recipes/` | `GET` | Fetch the list of recipes created by the current user |
| SaveCollection | `/api/users/{id}/saves/` | `GET`, `POST` | List all saved recipe IDs; Save a recipe to the user's collection |
| SaveItem | `/api/users/{id}/saves/{rid}/` | `DELETE` | Remove a recipe from the saved collection |
| RecipeCollection | `/api/recipes/` | `GET`, `POST` | Browse recipes with pagination (`?limit=&offset=`), filtering (`?cuisine_type=`, `?title=`), and category aggregation (`?aggregate=categories`); Create a new recipe |
| RecipeItem | `/api/recipes/{id}/` | `GET`, `PUT`, `DELETE` | View full recipe details; Edit an existing recipe; Delete a recipe |
| RecipeIngredientCollection | `/api/recipes/{id}/ingredients/` | `GET`, `POST` | Load existing ingredient bindings for a recipe; Add a new ingredient binding to a recipe |
| RecipeIngredientItem | `/api/recipes/{id}/ingredients/{iid}/` | `PUT`, `DELETE` | Update amount/unit of an existing ingredient binding; Remove a specific ingredient from a recipe |
| RecipeNutrition | `/api/recipes/{id}/nutrition/` | `GET` | Calculate nutritional totals (calories, protein, carbs, fat) for a recipe |
| IngredientCollection | `/api/ingredients/` | `GET`, `POST` | Fetch all ingredient names for autocomplete suggestions; Create a new ingredient |
| IngredientItem | `/api/ingredients/{id}/` | `GET` | Resolve an ingredient's name, nutritional values, and allergy tags |

---

### Functional requirements

📑  **Content that must be included in the section**

Provide a use case diagram of your application. For each case, specify which is the API resource/s that cover the given functionality
![Use Case Diagram](uploads/daily_bowl_use_case_diagram.png)

---

✏ The following use case diagram describes all functional capabilities of the Daily Bowl client. The single actor is the User. Use cases are grouped into five functional areas: Authentication, Recipe Discovery, Recipe Management, Personal Profile, and Social.

#### **Discussion of Use Cases**

**Authentication (UC1–UC3):** Before accessing any personal features, a user must register an account (`POST /api/users/`) and log in (`POST /api/tokens/`) to obtain an API key. The API key is stored locally in the device's secure preferences and attached to all subsequent requests. Logout (`DELETE /api/tokens/`) revokes the key and clears local session state. All recipe browsing and discovery features remain available without authentication.

**Recipe Discovery (UC4–UC8):** The primary entry point is browsing recipes by cuisine type (`GET /api/recipes/?cuisine_type={type}`) . This maps to the "Explore" feed and the categorized-recipe page that opens when a category card is tapped. Users may also search by title from the categorized-recipe page's app bar. Tapping any recipe card navigates to the recipe detail screen, which fetches the full recipe (`GET /api/recipes/{id}/`), its ingredient bindings (`GET /api/recipes/{id}/ingredients/`), individual ingredient details for allergy information (`GET /api/ingredients/{id}/`), and computed nutrition totals (`GET /api/recipes/{id}/nutrition/`). Allergy tags are color-coded against the user's own allergy profile (`GET /api/users/{id}/`).

**Recipe Management (UC9–UC12):** Authenticated users can create new recipes from scratch (`POST /api/recipes/` + `POST /api/ingredients/` + `POST /api/recipes/{id}/ingredients/`) including uploading a photo from the device camera or gallery. Editing a recipe (`PUT /api/recipes/{id}/`) pre-fills the creation form with existing data, resolves ingredient names via `GET /api/ingredients/{id}/`, and replaces the old ingredient bindings (`DELETE /api/recipes/{id}/ingredients/` + re-create). Deleting a recipe (`DELETE /api/recipes/{id}/`) is available by swiping left on a recipe card in the user's profile "My Recipes" list.

**Personal Profile (UC13–UC17):** The profile screen shows the user's name, recipe count, save count, and an activity heatmap built from locally-tracked events. It also lists the user's own recipes (`GET /api/users/{id}/recipes/`) and provides access to the weekly nutrition report and saved recipe list (`GET /api/users/{id}/saves/`). Profile settings (`PUT /api/users/{id}/`) support changing name, email, and password. Allergy settings (`PUT /api/users/{id}/`) let users select from a predefined list of allergens, cached locally for instant display and synced to the server.

**Social (UC18):** From the recipe detail screen, users can invoke the system share sheet (`share_plus` plugin) to share a recipe title and description to other apps.

---

## Client design

### GUI layout

📑  **Content that must be included in the section**

Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from [https://zapier.com/blog/best-wireframe-tools/](https://zapier.com/blog/best-wireframe-tools/). [Pencil](http://pencil.evolus.vn/Default.html) is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.

---

✏ _Add your diagrams here_

---

### Screen workflow

📑  **Content that must be included in the section**

Draw the screen workflow of your client (show the possible screens that you can access from one specific screen, that is a hierarchy of screens)

---

✏ ![Screen Workflow](uploads/flow_of_ui.png)

## Client implementation

💻 **TODO: SOFTWARE TO DELIVER IN THIS SECTION**

**The code repository must contain:**

- [x] The source code for the client application. 
- [x] External libraries. You can also report them in the [README.md](app://obsidian.md/doc/README.md) if the libraries are very big or need to be installed.
- [ ] The code for testing the application (if it exists).
- [ ] We recommend to include a set of scripts to run your application and tests (if they exist).
- [ ] A [README.md](app://obsidian.md/doc/README.md) file containing:
    - [x] Dependencies (external libraries)
    - [x] How to setup/install the client
    - [x] How to configure and run the client
    - [ ] How to run the different tests of your client (if you have implemented unit testing)

**NOTE: Your code MUST be clearly documented.** For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code. **addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated by AI.**

---

✏ _Implement your client and include a few screenshots of the final version of the client to show that meets the requirements_

---

# Auxiliary Service

## Service description

### Overview

📑  **Content that must be included in the section**

You must provide a description of the service. You must clarify which are the goals of the service and how it interacts with your API (and possibly the client). The service can be autonomous entity that does some automated work on the API (data cleaning, calculating composites etc.), or it can be commanded from the client interface to perform heavier tasks that would clog the API server itself (statistics generation, recommendation algorithms etc.).

---

The auxiliary service is an asynchronous worker responsible for generating personalized nutrition reports. The workflow begins when the client submits a POST request to /users/{user}/reports/, allowing the user to select specific recipes, then receive feedback on dietary intake suggestions. To process this job, the auxiliary service proactively calls the main dbms API's Recipe Nutrition endpoint (GET /api/recipes/{recipe_id}/nutrition/) to extract detailed nutritional data for the selected recipes. Afterward, the client simply polls the main dbms API to check the report's generation status or to download the final PDF. Because nutritional data aggregation and PDF rendering are highly compute- and I/O-intensive tasks. Executing these operations synchronously on the main API server would block the main thread for extended periods, severely degrading system throughput and resulting in timeouts and unresponsiveness.

---

### Functional requirements

📑  **Content that must be included in the section**

Provide a diagram that shows how the service communicates with other parts in the ecosystem.

---

✏ _Put your diagram here_

---

## Auxiliary service implementation

💻     **TODO: SOFTWARE TO DELIVER IN THIS SECTION**

**The code repository must contain:**

1. The source code for the auxiliary service. 
2. External libraries. You can also report them in the [README.md](app://obsidian.md/doc/README.md) if the libraries are very big or need to be installed.
3. The code for testing the service (if it exists).
4. We recommend to include a set of scripts to run your service and tests (if they exist).
5. A [README.md](app://obsidian.md/doc/README.md) file containing:
    - Dependencies (external libraries)
    - How to setup/install the service
    - How to configure and run the service
    - How to run the different tests of your service (if you have implemented unit testing)

**NOTE: Your code MUST be clearly documented.** For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code. **Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated by AI.**

---

✏ _Do not need to write anything here. Implement your service_

---

# Use of AI

---

📝 If you have use AI during this deliverable, explain what tool/s you have used and how.

---

# Resources allocation

| **Task**                         | **Student**  | **Estimated time** |
| -------------------------------- | ------------ | ------------------ |
| Figma Mobile App Design          | Anqi Zhou    | 10h                |
| Flutter App Code Base            | Anqi Zhou    | 5h                 |
| Flutter App: Pages about Recipes | Tianyi Liu   | 20h                |
| Flutter App: Pages about Users   | Anqi Zhou    | 20h                |
| Test, Details and Debug          | All          | 20h                |
| Auxiliary Service                | Junxuan Ling | 20h                |
