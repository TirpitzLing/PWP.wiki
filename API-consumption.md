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

✏ The following use case diagram describes all functional capabilities of the Daily Bowl client. The single actor is the User. Use cases are grouped into four functional areas: Authentication, Recipe Discovery, Recipe Management, and Personal Profile.

#### **Discussion of Use Cases**

**Authentication (UC1–UC3):** Before accessing any personal features, a user must register an account (`POST /api/users/`) and log in (`POST /api/tokens/`) to obtain an API key. The API key is stored locally in the device's secure preferences and attached to all subsequent requests. Logout (`DELETE /api/tokens/`) revokes the key and clears local session state. All recipe browsing and discovery features remain available without authentication.

**Recipe Discovery (UC4–UC7):** The entry point is the Explore feed, which loads paginated recipes (`GET /api/recipes/?limit=&offset=`). The Category screen fetches cuisine-type groupings via `GET /api/recipes/?aggregate=categories` and a preview image per category via `GET /api/recipes/?cuisine_type={type}&limit=1`. Tapping a category card opens the categorized-recipe page filtered by cuisine type (`GET /api/recipes/?cuisine_type={type}`). The recipe detail screen fetches recipe data (`GET /api/recipes/{id}/`), ingredient bindings (`GET /api/recipes/{id}/ingredients/`), each ingredient's allergy tags (`GET /api/ingredients/{id}/`), and nutritional totals (`GET /api/recipes/{id}/nutrition/`). Allergy tags are color-coded against the user's own allergy profile (`GET /api/users/{id}/`).

**Recipe Management (UC8–UC11):** Authenticated users create recipes (`POST /api/recipes/`) with ingredients (`POST /api/ingredients/` + `POST /api/recipes/{id}/ingredients/`) and an optional camera/gallery photo. Editing (`PUT /api/recipes/{id}/`) pre-fills the form with existing data including resolved ingredient names (`GET /api/ingredients/{id}/`). During save, the code compares submitted ingredients against the original set: for existing bindings it updates amount/unit via `PUT /api/recipes/{id}/ingredients/{iid}/`; for newly added ingredients it creates bindings via `POST /api/recipes/{id}/ingredients/`; for removed ingredients it calls `DELETE /api/recipes/{id}/ingredients/{iid}/`. Recipe deletion (`DELETE /api/recipes/{id}/`) is triggered by swiping left on a recipe card in the user's "My Recipes" list.

**Personal Profile (UC12–UC16):** The profile screen displays user name, recipe and save counts, plus an activity heatmap built from locally-tracked creation/save/cook events. "My Recipes" lists recipes created by the user (`GET /api/users/{id}/recipes/`). Saved recipes are listed via `GET /api/users/{id}/saves/` and individually fetched (`GET /api/recipes/{id}/`). The weekly nutrition report is computed from locally-persisted cooked-recipe data, with individual recipe details fetched via `GET /api/recipes/{id}/`. Profile settings (`PUT /api/users/{id}/`) allow changing name, email, and password. Allergy settings (`PUT /api/users/{id}/`) sync a user-selectable list of 14 allergens, cached locally for instant display.

---

## Client design

### GUI layout

The following screenshots show every screen of the Daily Bowl client application.  These were captured directly from a running Flutter web build.

| Screen | Screenshot |
|---|---|
| Explore Feed | ![](uploads/ui/Weixin%20Image_20260512215808_4176_233.jpg) |
| Recipe Details Page | ![](uploads/ui/Weixin%20Image_20260512215811_4177_233.jpg) |
| Categorized Recipe Page | ![](uploads/ui/Weixin%20Image_20260512215814_4178_233.jpg) |
| Categories Detail | ![](uploads/ui/Weixin%20Image_20260512215816_4179_233.jpg) |
| Saved Recipes Page | ![](uploads/ui/Weixin%20Image_20260512215821_4180_233.jpg) |
| Profile Page | ![](uploads/ui/Weixin%20Image_20260512215824_4181_233.jpg) |
| Profile Information Page | ![](uploads/ui/Weixin%20Image_20260512215826_4182_233.jpg) |
| Allergies Setting Page | ![](uploads/ui/Weixin%20Image_20260512215828_4183_233.jpg) |
| Log out | ![](uploads/ui/Weixin%20Image_20260512215829_4184_233.jpg) |
| Login | ![](uploads/ui/Weixin%20Image_20260512215831_4185_233.jpg) |
| Register Page | ![](uploads/ui/Weixin%20Image_20260512215832_4186_233.jpg) |
| Profile Page - Edit My Recipes | ![](uploads/ui/Weixin%20Image_20260512215834_4187_233.jpg) |
| Delete Recipe Prompt | ![](uploads/ui/Weixin%20Image_20260512215836_4188_233.jpg) |
| Edit Recipes Details 1 | ![](uploads/ui/Weixin%20Image_20260512215839_4189_233.jpg) |
| Edit Recipes Details 2 | ![](uploads/ui/Weixin%20Image_20260512215841_4190_233.jpg) |
| Profile Page - Cooking Heatmap | ![](uploads/ui/Weixin%20Image_20260512215926_4191_233.jpg) |
| Create Recipe Page | ![](uploads/ui/Weixin%20Image_20260512220006_4192_233.jpg) |
| Weekly Report 1 | ![](uploads/ui/Weixin Image_20260513051110_962_328.png) |
| Weekly Report 2 | ![](uploads/ui/Weixin Image_20260513051130_963_328.png) |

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
- [x] The code for testing the application (if it exists).
- [ ] We recommend to include a set of scripts to run your application and tests (if they exist).
- [ ] A [README.md](app://obsidian.md/doc/README.md) file containing:
    - [x] Dependencies (external libraries)
    - [x] How to setup/install the client
    - [x] How to configure and run the client
    - [ ] How to run the different tests of your client (if you have implemented unit testing)

**NOTE: Your code MUST be clearly documented.** For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code. **addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated by AI.**

---

About the client, refer to its repository: https://github.com/zhouanqi1231/daily_bowl

---

# Auxiliary Service

## Service description

### Overview

📑  **Content that must be included in the section**

You must provide a description of the service. You must clarify which are the goals of the service and how it interacts with your API (and possibly the client). The service can be autonomous entity that does some automated work on the API (data cleaning, calculating composites etc.), or it can be commanded from the client interface to perform heavier tasks that would clog the API server itself (statistics generation, recommendation algorithms etc.).

---

The auxiliary service is an autonomous, event-driven microservice equipped with its own API and asynchronous worker, dedicated to generating weekly cooked nutrition reports.

Workflow:
The process begins when a client submits a POST request through the Nginx API gateway, which routes the traffic directly to the auxiliary service. This request contains a list of weekly cooked recipes for dietary intake analysis. To guarantee a fast response time, the auxiliary API immediately enqueues a job event to RabbitMQ and returns a "pending" status to the client. In the background, the auxiliary worker consumes the event and proactively calls the main DBMS API's Recipe Nutrition endpoint (GET /api/recipes/{recipe_id}/nutrition/) over the internal network to extract detailed nutritional data. After aggregating the data and rendering the PDF file, the worker saves the report locally. Subsequently, the client periodically polls the auxiliary service via the Nginx gateway to ask if the generation is complete. Once the service confirms the work is done, the client then sends a separate GET request to download the final PDF.

Justification:
Because nutritional data aggregation and PDF layout rendering are highly compute- and I/O-intensive tasks. Executing these operations synchronously within the main DBMS API would block its main thread for extended periods. During peak traffic, this would exhaust the main server's worker pool, severely degrading overall system throughput and resulting in timeouts, unresponsiveness, and the failure of core database operations. 

---

### Functional requirements

📑  **Content that must be included in the section**

Provide a diagram that shows how the service communicates with other parts in the ecosystem.

---

✏ ![Auxiliary Service Communication Diagram](uploads/aux_comm.png)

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

- Gemini was used during the initial development of the mobile app, for the students were not familiar with Flutter before. This includes a list of questions regarding how Flutter works and request for guidance while implementing the design.
- Gemini was also used to implement complex widgets of the app, such as the heatmap.


# Resources allocation

| **Task**                         | **Student**  | **Estimated time** |
| -------------------------------- | ------------ | ------------------ |
| Figma Mobile App Design          | Anqi Zhou    | 10h                |
| Flutter App Code Base            | Anqi Zhou    | 5h                 |
| Flutter App: Pages about Recipes | Tianyi Liu   | 20h                |
| Flutter App: Pages about Users   | Anqi Zhou    | 20h                |
| Test, Details and Debug          | All          | 20h                |
| Auxiliary Service                | Junxuan Ling | 15h                |
| Auxiliary Service                | Tianyi Liu   | 15h                |
