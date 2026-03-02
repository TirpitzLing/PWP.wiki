# 1 RESTful API implementation

## 1.1 List of implemented resources

Our implemented resources are listed as below.

| Resource name              | Resource url                                            | Resource description                                         | Supported Methods      | Implemented |
| -------------------------- | ------------------------------------------------------- | ------------------------------------------------------------ | ---------------------- | ----------- |
| RecipeCollection           | `/api/recipes/`                                         | List all recipes or create a new recipe                      | `GET`, `POST`          | yes         |
| RecipeItem                 | `/api/recipes/{id}/`                                    | Retrieve, update, or delete a specific recipe                | `GET`, `PUT`, `DELETE` | yes         |
| RecipeIngredientCollection | `/api/recipes/{recipe_id}/ingredients/`                 | List or add ingredients for a specific recipe                | `GET`, `POST`          | yes         |
| RecipeIngredientItem       | `/api/recipes/{recipe_id}/ingredients/{ingredient_id}/` | Update amount/unit, or remove a specific ingredient          | `PUT`, `DELETE`        | yes         |
| SaveCollection             | `/api/users/{user_id}/saves/`                           | List or save recipes for a specific user                     | `GET`, `POST`          | yes         |
| SaveItem                   | `/api/users/{user_id}/saves/{recipe_id}/`               | Remove a saved recipe for a specific user                    | `DELETE`               | yes         |
| IngredientCollection       | `/api/ingredients/`                                     | List all available ingredients (used for frontend searching) | `GET`, `POST`          | yes         |
| IngredientItem             | `/api/ingredients/{id}/`                                | Retrieve specific ingredient details (nutrition, allergy)    | `GET`, `PUT`           | yes         |
| UserCollection             | `/api/users/`                                           | Register a new user or list users                            | `GET`, `POST`          | yes         |
| UserItem                   | `/api/users/{id}/`                                      | Retrieve or update user profile (e.g., update allergies)     | `GET`, `PUT`, `DELETE` | yes         |
| UserRecipeCollection       | `/api/users/{user_id}/recipes/`                         | List recipes created by a specific user                      | `GET`                  | yes         |
| RecipeNutrition            | `/api/recipes/{id}/nutrition/`                          | Calculate total calories, carbs, etc., from ingredients      | `GET`                  | yes         |

## 1.2 Basic implementation

**The code repository must contain:**

1. [x] The source code for the RESTful API `dbms/`
2. [x] The external libraries that you have used `requirements.txt`
3. [x] We recommend to include a set of scripts to setup and run your server
4. [x] A database file or the necessary files and scripts to automatically populate your database. 
5. [ ] A [README.md](app://obsidian.md/documents/README.md) file containing:
    - [ ] Dependencies (external libraries)
    - [ ] How to setup the framework.
    - [ ] How to populate and setup the database.
    - [ ] How to setup (e.g. modifying any configuration files) and run your RESTful API.
    - [ ] ? The URL to access your API (usually *nameofapplication/api/version/*)=> the path to your application. We mean the entry point, the main endpoint of your API.
- [ ] ? _Do not forget to include in the [README.md](app://obsidian.md/doc/README.md) file which is the path to access to your application remotely._
- [ ] **NOTE: Your code MUST be clearly documented.** For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail).  
- [ ] **In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated with the help of AI. Always provide a link to the original source. This includes links to the course material.**

---

### 1.2.1 RESTful API testing

**The code repository must contain:**

1. [x] The code to test your RESTful API (Functional test)  `tests/api_test.py`
    - [x] The code of the test MUST be commented indicating what you are going to test in each test case.
    - [x] The test must include values that force error messages
2. [x] The external libraries that you have used `requirements.txt`
3. [ ] We recommend to include a set of scripts to execute your tests.
4. [x] A database file or the necessary files and scripts to automatically populate your database.
5. [x] A [README.md](app://obsidian.md/documents/README.md) file containing:
    - [x] Dependencies (external libraries)
    - [x] Instructions on how to run the different tests for your application.
- [x] Do not forget to include in the [README.md](app://obsidian.md/doc/README.md) the instructions on how to run your tests. Discuss briefly which were the main errors that you detected thanks to the functional testing.
- [x] Remember that you MUST implement a functional testing suite. A detailed description of the input / output in the a REST client plugin.
- [x] In this section it is your responsibility that your API handles requests correctly. All of the supported methods for each resource should work. You also need to show that invalid requests are properly handled, and that the response codes are correct in each situation.

---

✏ *Most important part of this section is completing the implementation. Write down here a short reflection on which are the main errors you have solved thanks to the functional tests.*

During the initial phase of functional testing, I started with a test skeleton provided by my teammate. To achieve full score in code coverage (>96%) and ensure all corner cases were rigorously addressed, I iteratively expanded and refactored the test suite. Through this automated testing process, I discovered and resolved several deep architectural and logical bugs:

1. URL Converter Interception Logic (404 vs. 204 Error)
  When testing the deletion of a non-existent saved recipe, I expected the API to return a 204 No Content (if the save doesn't exist, do nothing and return success). However, the test kept failing with assert 404 == 204. By analyzing the test logs, I realized that passing a fake recipe ID (e.g., 99) caused the custom RecipeConverter to intercept the request at the routing level and throw a 404 Not Found before the request ever reached the view logic. I fixed the test by passing a real recipe ID (e.g., 3) that the user simply hadn't saved yet. This successfully bypassed the converter's interception and perfectly validated the deep if not existing: fallback logic in the endpoint.

2. Authentication Header Pollution (401 vs. 403 Error)
  When testing authorization boundaries (e.g., using User 2's API key to modify User 1's recipe, expecting a 403 Forbidden), the API unexpectedly returned a 401 Unauthorized. The functional tests helped me pinpoint a critical bug in our custom test client (AuthHeaderClient). By using headers.extend() to inject the secondary test key, Flask did not overwrite the original default key but concatenated them instead (e.g., "dbms-api-key": "key1, key2"), causing the server to reject the malformed token entirely. Fixing this deepened our understanding of HTTP header management and test environment isolation.

3. Database Integrity Constraints and Exception Handling (500 Server Error to 409 Conflict)
  While testing user profile updates (PUT /api/users/{id}/), the test cases exposed a NOT NULL constraint failed crash when the created_at field was omitted. More importantly, attempting to change a username to one that was already taken triggered an unhandled SQLAlchemy IntegrityError, resulting in a 500 Internal Server Error. This boundary testing prompted me to implement a try...except IntegrityError block in the view function to safely rollback the database (db.session.rollback()) and gracefully return a standard 409 Conflict response.

4. Serialization and Assertion Mismatches (KeyError)
  After testing the POST method for saving a recipe, my initial test tried to assert that the returned JSON contained the recipe's title, which immediately triggered a KeyError: 'title'. This made me realize that the Save model's serialize() method was designed to return only the foreign key relationships (recipe_id and user_id) rather than joining the full recipe details. This finding helped me correct the test assertions and better align the data contract expectations between the API and the client.

**Test Coverage Report:**

![Test Coverage Report](./uploads/image-20260302175449574.png)

---

## ## 1.3 REST conformance

### 1.3.1 Addressability

Every entity or collection is exposed as a unique, addressable resource through a specific URI. Through the route registration in `api.py`, the resource hierarchy is very clear.

**Examples**: 
- Retrieving the collection of all recipes is done via `/api/recipes/`, while precisely locating a specific recipe uses the path `/api/recipes/{recipe_id}/`. 
- For nested associated resources, e.g. a specific ingredient within a specific recipe, there is also a uniquely addressable path: `/api/recipes/{recipe_id}/ingredients/{ingredient_id}/`.

### 1.3.2 Uniform Interface

The API uses standard HTTP methods and JSON-based data formats across all resources to perform CRUD operations, and it returns standard HTTP status codes.

- **GET (Read)**: Used for idempotent retrieval of resources. For example, `GET /api/ingredients/` fetches a paginated list of ingredients, and `GET /api/recipes/1/nutrition/` calculates and retrieves the total nutritional values for `recipe 1`.
- **POST (Create)**: Used to add new resources to a collection. For example, `POST /api/users/` registers a new user, and `POST /api/users/1/saves/` adds a recipe to a user's saved recipe collection.
- **PUT (Update)**: Used to update the details of an existing resource. For example, `PUT /api/users/1/` accepts a json-payload with new password or allergy information to update `user_1`'s profile, returning a `204 No Content` upon success.
- **DELETE (Delete)**: Used to remove resources. For example, `DELETE /api/recipes/1/ingredients/2/` removes `ingredient_2` from `recipe_1`.
- **Standard Status Codes**: The code provides comprehensive error handling, such as returning `400 Bad Request` for missing parameters, `409 Conflict` when attempting to create duplicate data, and `415 Unsupported Media Type` for non-json payloads.

### 1.3.3 Statelessness

The API does not rely on server-side sessions or cookies to maintain client state. Every single request must be independent and contain all the information necessary for the server to verify and process it.

**Example**: In `auth.py` implementation, a custom API Key authentication mechanism is used. For any operation protected by the `@api_key_required` decorator (such as updating a recipe), the client must include a valid `dbms-api-key` in the HTTP request headers. The server hashes and verifies this token upon each request and forgets it immediately after processing, without maintaining any connection state.

### 1.3.4 Connectedness

The system does not implement a hypermedia-driven API (HATEOAS). However, the code follows part of the connectedness principle, especially during resource creation, returning the location of the created item to guide the client.

**Example**: When a client successfully creates a new resource via a `POST` request (e.g., in `RecipeCollection` or `UserCollection`), the server not only returns a `201 Created` status but also utilizes Flask's `url_for()` to dynamically generate the exact URI of the new resource. This URI is returned in the `Location` field of the HTTP response header (e.g., `Location: /api/recipes/4/`). This allows the client to directly access or further interact with the newly created resource.

---

## 1.4 Extras

### 1.4.1 URL Converters

URL converters are used to automatically transform URL parameters into database objects. Instead of manually querying the database inside every endpoint, converters handle lookup and validation in a centralized way, ensuring that invalid identifiers return a 404 Not Found. A trade-off is that converters introduce an automatic database query during every routing, slightly reducing transparency.

## 1.5 Use of URL Parameters

| URL Parameter             | Converter Used              | Property / Reason                                                                                                              |
| ------------------------- | --------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `<recipe:recipe>`         | Yes – `RecipeConverter`     | Converts URL value into a `Recipe` object using `Recipe.id` primary key. Used wherever a specific recipe resource is required. |
| `<user:user>`             | Yes – `UserConverter`       | Converts identifier into a `User` object using `User.id`, ensuring the user exists before request handling.                    |
| `<ingredient:ingredient>` | Yes – `IngredientConverter` | Converts identifier into an `Ingredient` object using `Ingredient.id` for ingredient-specific operations.                      |

---

### 1.4.2 Schema Validation

---

Each model defines a JSON schema to validate incoming API data and ensure consistency between client requests and database constraints. The schemas primarily follow three design decisions:

**1. Required vs Optional Fields**
Fields marked nullable=False or logically essential for resource creation are placed in the required list. Optional database columns use ["type", "null"] so partial updates and flexible input are allowed.

**2. Type Validation Based on Database Columns**
Schema types directly mirror SQLAlchemy column types. Datetime values are validated as ISO-8601 strings to remain JSON-compatible while preserving precision.

**3. Security and API Design Choices**
Sensitive information is carefully handled to maintain security while keeping the API simple. Passwords are only accepted during deserialization and are never returned in responses. API keys are stored in hashed form and excluded from serialization. Foreign key fields such as `created_by`, `recipe_id`, and `user_id` are validated as integer identifiers rather than nested objects, reducing payload complexity and avoiding unnecessary validation dependencies.

Overall, the schemas prioritize minimal required input, database-aligned validation, and security-conscious exposure of fields.

---

### 1.4.3 Caching

Caching is done as introduced in the material.

The caching decisions for all the GET methods and the cache invalidation strategy is explained as below.

#### 1.4.3.1 Caching decisions

The caching strategy is to cache data which is frequently read and does not change frequently. It improves performance by reducing the number of database queries. A `timeout=None` is used, meaning the cache does not expire automatically and is invalidated by specific events.

**cached:**

- `GET /api/recipes/` (RecipeCollection)
	- Cached with `query_string=True`.
	- Justification: The list of recipes is a primary entry point and is read frequently. Caching improves performance. `query_string=True` is used to differentiate between pages of results (`limit &offset`).
- `GET /api/recipes/<recipe>/` (RecipeItem)
	- Cached.
	- Justification: Individual recipe details are read frequently. The data is static until the recipe is updated.
- `GET /api/recipes/<recipe>/nutrition/` (RecipeNutrition)
	- Cached.
	- Justification: Calculating nutritional information involves iterating through ingredients and performing calculations, making it expensive. Since the nutrition for a recipe only changes when the ingredients change, caching the result is effective.
- `GET /api/ingredients/` (IngredientCollection)
	- Cached with `query_string=True`.
	- Justification: Ingredients are foundational data. They are read frequently and the collection is paginated.
- `GET /api/ingredients/<ingredient>/` (IngredientItem)
	- Cached.
	- Justification: Individual ingredient details are static and read often.
- `GET /api/recipes/<recipe>/ingredients/` (RecipeIngredientCollection)
	- Cached.
	- Justification: The list of ingredients for a recipe is requested every time the recipe's detail is read. The data only changes when the recipe is modified.
	**not cached:**

- `GET /api/users/` (UserCollection)
	- Justification: User registration can be frequent. A list of all users is also sensitive information.
- `GET /api/users/<user>/` (UserItem)
	- Justification: This endpoint returns a user's private data. To keep personal information safe, it's better to fetch this data directly from the database.
- `GET /api/users/<user>/recipes/` (UserRecipeCollection)
	- Justification: This returns a list of recipes created by a specific user. This list changes whenever the user creates a new recipe. So, not caching ensures the user always see the newest list.
- `GET /api/users/<user>/saves/` (SaveCollection)
	- Justification: The list of a user's saved recipes is specific to that user and can change frequently as they save or unsave items. So, not caching ensures the user always see the newest list.
#### 1.5.2.2 Cache Invalidation

The invalidation strategy is to clear the entire cache using `cache.clear()` after any `POST`, `PUT`, or `DELETE` operation that modifies data.

When a recipe, ingredient, or recipe-ingredient relationship is created, updated, or deleted, the `cache.clear()` function is called. This purges all items from the cache. It guarantees that no stale data will ever be served, as all cached data is removed upon any modification.

**Admittedly, it's a brute-force approach.** A small change can bring complete cache flush. The machemism can be improved into a more fine-grained way in the future.

---
### 1.4.4 Authentication

Authentication is done using API-key.

Whenever a new user account is created, the project generates and returns a new api-key for the user (`secrets.token_hex(32)`). The key is only shown to the user once in plaintext after the creation success. Then, the key is stored in the database after hashing (`hash_key`).

A function `api_key_required()` is implemented to check the api-key (hash the raw api-key and match the result in the database) and return `Unauthorized` error if the key is empty or does not exist in the database. After that, this function is used as a decorator for resource operations requiring authentication such as `RecipeCollection.post()` (to create a new recipe) and `RecipeItem.put()` (to update the user's own recipe).

An `AuthHeaderClient` is implemented in `test.py` to put `TEST_KEY` into the request header for later testing. Scenario `401 unauthorized` is included in the testing case.

**Examples:** 
- `RecipeCollection.post`: to create a recipe, the user must have registered.
- `RecipeItem.delete`: to delete a recipe, the user must be the owner.
- `SaveCollection.get`: only one's self can see one's save collection.
- `UserItem.put`: only one's self can update one's personal profile.

---

# 2 Use of AI

- Gemini in VSCode used to generate the initial swagger document `swagger.yaml` for the interfaces.
	- prompt:
	    - "I want to add swagger doc to my project, give me guidance on how to do it"
	    - "provide written doc in one file for these interfaces including params and returns (code pasting)"
	- modification: Later documentation update.
- Gemini used after initial test functions to generate similar test functions for other resources. 
	- prompt:
		- "According to the existing test cases, write tests for these interfaces (code pasting)."
	- modification: Final improvement of test coverage was done manually.
- Gemini is used for improving coverage rate of the test.
	- prompt: "Based on this test log, could give me some suggestion on what I could improve to increase the coverage rate".
	- modification: Improved testing script based on AI suggestions.
	

---
# 3 Resources allocation

|         **Task**         | **Student**  | **Estimated time** |
| :----------------------: | :----------: | :----------------: |
|   API resource design    |     All      |         5h         |
| API implementation part1 | Junxuan Ling |        20h         |
| API implementation part2 |  Anqi Zhou   |        20h         |
|         Testing          |  Tianyi Liu  |        30h         |
|       Wiki & Docs        |     All      |        20h         |
