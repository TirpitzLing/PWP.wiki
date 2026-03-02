# RESTful API implementation

## List of implemented resources

Our implemented resources are listed as below.

| Resource name              | Resource url                                            | Resource description                                         | Supported Methods      | Implemented |
| -------------------------- | ------------------------------------------------------- | ------------------------------------------------------------ | ---------------------- | ----------- |
| RecipeCollection           | `/api/recipes/`                                         | List all recipes or create a new recipe                      | `GET`, `POST`          | y           |
| RecipeItem                 | `/api/recipes/{id}/`                                    | Retrieve, update, or delete a specific recipe                | `GET`, `PUT`, `DELETE` | y           |
| RecipeIngredientCollection | `/api/recipes/{recipe_id}/ingredients/`                 | List or add ingredients for a specific recipe                | `GET`, `POST`          | y           |
| RecipeIngredientItem       | `/api/recipes/{recipe_id}/ingredients/{ingredient_id}/` | Update amount/unit, or remove a specific ingredient          | `PUT`, `DELETE`        | y           |
| SaveCollection             | `/api/users/{user_id}/saves/`                           | List or save recipes for a specific user                     | `GET`, `POST`          | y           |
| SaveItem                   | `/api/users/{user_id}/saves/{recipe_id}/`               | Remove a saved recipe for a specific user                    | `DELETE`               | y           |
| IngredientCollection       | `/api/ingredients/`                                     | List all available ingredients (used for frontend searching) | `GET`, `POST`          | y           |
| IngredientItem             | `/api/ingredients/{id}/`                                | Retrieve specific ingredient details (nutrition, allergy)    | `GET`, `PUT`           | y           |
| UserCollection             | `/api/users/`                                           | Register a new user or list users                            | `GET`, `POST`          | y           |
| UserItem                   | `/api/users/{id}/`                                      | Retrieve or update user profile (e.g., update allergies)     | `GET`, `PUT`, `DELETE` | y           |
| UserRecipeCollection       | `/api/users/{user_id}/recipes/`                         | List recipes created by a specific user                      | `GET`                  | y           |
| RecipeNutrition            | `/api/recipes/{id}/nutrition/`                          | Calculate total calories, carbs, etc., from ingredients      | `GET`                  | y           |
## Basic implementation

**The code repository must contain:**

1. [x] The source code for the RESTful API 
2. [x] The external libraries that you have used
3. [ ] We recommend to include a set of scripts to setup and run your server
4. [ ] A database file or the necessary files and scripts to automatically populate your database.
5. [ ] A [README.md](app://obsidian.md/documents/README.md) file containing:
	- Dependencies (external libraries)
	- How to setup the framework.
	- How to populate and setup the database.
	- How to setup (e.g. modifying any configuration files) and run your RESTful API.
	- The URL to access your API (usually _nameofapplication/api/version/_)=> the path to your application. We mean the entry point, the main endpoint of your API.

_Do not forget to include in the [README.md](app://obsidian.md/doc/README.md) file which is the path to access to your application remotely._

**NOTE: Your code MUST be clearly documented.** For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail).  
**In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated with the help of AI. Always provide a link to the original source. This includes links to the course material.**  

---

✏ _You do not need to write anything in this section, just complete the implementation._

---

### RESTful API testing

💻     **TODO: SOFTWARE TO DELIVER IN THIS SECTION**

**The code repository must contain:**

1. The code to test your RESTful API (Functional test)
    - The code of the test MUST be commented indicating what you are going to test in each test case.
    - The test must include values that force error messages
2. The external libraries that you have used
3. We recommend to include a set of scripts to execute your tests.
4. A database file or the necessary files and scripts to automatically populate your database.
5. A [README.md](app://obsidian.md/documents/README.md) file containing:
    - Dependencies (external libraries)
    - Instructions on how to run the different tests for your application.

Do not forget to include in the [README.md](app://obsidian.md/doc/README.md) the instructions on how to run your tests. Discuss briefly which were the main errors that you detected thanks to the functional testing.

Remember that you MUST implement a functional testing suite. A detailed description of the input / output in the a REST client plugin.

In this section it is your responsibility that your API handles requests correctly. All of the supported methods for each resource should work. You also need to show that invalid requests are properly handled, and that the response codes are correct in each situation.  

---

✏ _Most important part of this section is completing the implementation. Write down here a short reflection on which are the main errors you have solved thanks to the functional tests._

---

## REST conformance

📑  **Content that must be included in the section**

Explain briefly how your API meets REST principles. Focus specially in presenting the 4 principles: **Addressability, Uniform interface, Statelessness and Connectedness**. Provide examples (e.g. how does each HTTP method work in your API).

---

✏ _Write your text here_

---

## Extras

📑  **Details on extra features**

### URL Converters

📑  **Fill this section if you used URL converters**

---

✏ _Write your text here_

---

### Schema Validation

📑  **Fill this section if you used JSON schema validation**

---

✏ _Write your text here_

---

### Caching

📑  **Fill this section if you implemented server side caching**

---

✏ _Write your text here_

---

### Authentication

Authentication is done using API-key.

Whenever a new user account is created, the project generates and returns a new api-key for the user (`secrets.token_hex(32)`). The key is only shown to the user once in plaintext after the creation success. Then, the key is stored in the database after hashing (`hash_key`).

A function `api_key_required()` is implemented to check the api-key (hash the raw api-key and match the result in the database) and return `Unauthorized` error if the key is empty or does not exist in the database. After that, this function is used as a decorator for resource operations requiring authentication such as `RecipeCollection.post()` (to create a new recipe) and `RecipeItem.put()` (to update the user's own recipe).

An `AuthHeaderClient` is implemented in `test.py` to put `TEST_KEY` into the request header for later testing. Scenario `401 unauthorized` is included in the testing case.

---
# Use of AI

- Gemini in VSCode used to generate the initial swagger document `swagger.yaml` for the interfaces.
- prompt: 
	- "I want to add swagger doc to my project, give me guidance on how to do it"
	- "provide written doc in one file for these interfaces including params and returns (code pasting)"
- modification: Later documentation update.

---

# Resources allocation
|         **Task**         | **Student**  | **Estimated time** |
| :----------------------: | :----------: | :----------------: |
|   API resource design    |     All      |         5h         |
| API implementation part1 | Junxuan Ling |        15h         |
| API implementation part2 |  Anqi Zhou   |        15h         |
|         Testing          |  Tianyi Liu  |        15h         |

