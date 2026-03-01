# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. Please, remember that the API should be use a Resource Oriented Architecture</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Implement a RESTful API</li>
<li>Write tests for the API</li>
</ul>
</bloquote>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 21 points)</strong>
</summary>

<bloquote>
You can get a maximum of 21 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API implementation

## List of implemented resources

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
A list of all resourcess. Each resource should include its URL, a short description and supported methods. You should mark also which is the name of the class implementing the resource (if you have implemented such resource) Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the <a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum requirements section</a> from the Project work assignment. 

</bloquote>

</details>

---

:pencil2: *List your resources here. You can use the table below for listing resources. You can also list unimplemented resources if you think they are worth mentioning*

| Resource name              | Resource url                                            | Resource description                                         | Supported Methods      | Implemented |
| -------------------------- | ------------------------------------------------------- | ------------------------------------------------------------ | ---------------------- | ----------- |
| RecipeCollection           | `/api/recipes/`                                         | List all recipes or create a new recipe                      | `GET`, `POST`          |             |
| RecipeItem                 | `/api/recipes/{id}/`                                    | Retrieve, update, or delete a specific recipe                | `GET`, `PUT`, `DELETE` |             |
| RecipeIngredientCollection | `/api/recipes/{recipe_id}/ingredients/`                 | List or add ingredients for a specific recipe                | `GET`, `POST`          |             |
| RecipeIngredientItem       | `/api/recipes/{recipe_id}/ingredients/{ingredient_id}/` | Update amount/unit, or remove a specific ingredient          | `PUT`, `DELETE`        |             |
| SaveCollection             | `/api/users/{user_id}/saves/`                           | List or save recipes for a specific user                     | `GET`, `POST`          |             |
| SaveItem                   | `/api/users/{user_id}/saves/{recipe_id}/`               | Remove a saved recipe for a specific user                    | `DELETE`               |             |
| IngredientCollection       | `/api/ingredients/`                                     | List all available ingredients (used for frontend searching) | `GET`, `POST`          |             |
| IngredientItem             | `/api/ingredients/{id}/`                                | Retrieve specific ingredient details (nutrition, allergy)    | `GET`, `PUT`           |             |
| UserCollection             | `/api/users/`                                           | Register a new user or list users                            | `GET`, `POST`          |             |
| UserItem                   | `/api/users/{id}/`                                      | Retrieve or update user profile (e.g., update allergies)     | `GET`, `PUT`, `DELETE` |             |
| UserRecipeCollection       | `/api/users/{user_id}/recipes/`                         | List recipes created by a specific user                      | `GET`                  |             |
| RecipeNutrition            | `/api/recipes/{id}/nutrition/`                          | Calculate total calories, carbs, etc., from ingredients      | `GET`                  |             |

---

## Basic implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the RESTful API&nbsp;</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to setup and run your server </li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup the framework.</li>
			<li>How to populate and setup the database.</li>
			<li>How to setup (e.g. modifying any configuration files) and run your RESTful API.</li>
			<li>The URL to access your API (usually <em>nameofapplication/api/version/</em>)=&gt; the path to your application. We mean the entry point, the main endpoint of your API.</li>
		</ul>
	</li>
</ol>
<em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>

<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). 
&nbsp;<strong>In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated with the help of AI. Always provide a link to the original source. This includes links to the course material.</strong>
</bloquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

### RESTful API testing
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The code to test your RESTful API (Functional test)
		<ul>
			<li>The code of the test MUST be commented indicating what you are going to test in each test case.</li>
			<li>The test must include values that force error messages</li>
		</ul>
	</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to execute your tests.</li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>Instructions on how to run the different tests for your application.</li>
		</ul>
	</li>
</ol>
Do not forget to include in the <a href="doc/README.md">README.md</a> the instructions on how to run your tests. Discuss briefly which were the main errors that you detected thanks to the functional testing.

Remember that you MUST implement a functional testing suite. A detailed description of the input / output in the a REST client plugin.

In this section it is your responsibility that your API handles requests correctly. All of the supported methods for each resource should work. You also need to show that invalid requests are properly handled, and that the response codes are correct in each situation.
</bloquote>

</details>

---
:pencil2: *Most important part of this section is completing the implementation. Write down here a short reflection on which are the main errors you have solved thanks to the functional tests.*

---

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in presenting the 4 principles: <strong>Addressability, Uniform interface, Statelessness and Connectedness</strong>. Provide examples (e.g. how does each HTTP method work in your API). 
</bloquote>

</details>

---

:pencil2: 
##### Addressability
Every conceptual entity or collection in the API is exposed as a unique, addressable resource via a specific and clear URI. Through the routing design in api.py, the resource hierarchy is very well-defined.

**Examples**: Retrieving the collection of all recipes is done via `/api/recipes/`, while precisely locating (or modifying) a specific recipe uses the independent path `/api/recipes/{recipe_id}/`. For nested associated resources, such as a specific ingredient within a specific recipe, there is also a uniquely addressable path: `/api/recipes/{recipe_id}/ingredients/{ingredient_id}/`.

##### Uniform Interface

The API consistently uses standard HTTP methods and JSON-based data formats across all resources to perform CRUD (Create, Read, Update, Delete) operations, and it returns standard HTTP status codes.

- **GET (Read)**: Used for safe, idempotent retrieval of resources. For example, `GET /api/ingredients/` fetches a paginated list of ingredients, and `GET /api/recipes/1/nutrition/` calculates and retrieves the total nutritional values for that recipe.
- **POST (Create)**: Used to add new resources to a collection. For example, `POST /api/users/` registers a new user, and `POST /api/users/1/saves/` adds a recipe to a user's collection of saved recipes.
- **PUT (Update)**: Used to update the details of an existing resource. For example, `PUT /api/users/1/` accepts a JSON payload with new password or allergy information to update a user's profile, returning a `204 No Content` upon success.
- **DELETE (Delete)**: Used to remove resources. For example, `DELETE /api/recipes/1/ingredients/2/` removes a specific ingredient from a recipe.
- **Standard Status Codes**: The code utilizes comprehensive error handling, such as returning `400 Bad Request` for missing parameters, `409 Conflict` when attempting to create duplicate data, and `415 Unsupported Media Type` for non-JSON payloads, ensuring interface consistency and predictability.

##### Statelessness

The API does not rely on any server-side sessions or cookies to maintain client state. Every single request must be independent and contain all the information necessary for the server to verify and process it.

**Example**: In `auth.py` implementation, a custom API Key authentication mechanism is used. For any operation protected by the `@api_key_required` decorator (such as updating a recipe or viewing personal saves), the client must include a valid `dbms-api-key` in the HTTP request headers. The server independently hashes and verifies this token upon receiving each request and forgets it immediately after processing, without maintaining any connection state.

##### Connectedness 

While the system does not implement a fully hypermedia-driven API (HATEOAS), the code fully embraces the connectedness principle during the "resource creation" phase to guide the client's state transitions.

**Example**: When a client successfully creates a new resource via a `POST` request (e.g., in `RecipeCollection` or `UserCollection`), the server not only returns a `201 Created` status but also utilizes Flask's `url_for()` to dynamically generate the exact URI of the new resource. This URI is returned in the `Location` field of the HTTP response header (e.g., `Location: /api/recipes/4/`). This allows the client to directly access or further interact with the newly created resource via that link without needing to construct the URL manually.

---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each. Please, note that you need to **document here** those aspects if you want to be graded. Is not enough to include them in the code. 
</bloquote>

</details>

### URL Converters

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used URL converters</strong>
</summary>
<bloquote>
Write a short rationale of how URL converters are used, including your thoughts on the possible trade-offs. Go through all URL parameters in your API and describe whether they use a converter, what property is used for converting, or why it's not using a converter.
</bloquote>
</details>

---

URL converters are used to automatically transform URL parameters into database objects. Instead of manually querying the database inside every endpoint, converters centralize lookup and validation, ensuring that invalid identifiers return a 404 Not Found. A trade-off is that converters introduce an automatic database query during routing, which slightly reduces transparency.

## Use of URL Parameters

| URL Parameter | Converter Used | Property / Reason |
|---|---|---|
| `<recipe:recipe>` | Yes – `RecipeConverter` | Converts URL value into a `Recipe` object using `Recipe.id` primary key. Used wherever a specific recipe resource is required. |
| `<user:user>` | Yes – `UserConverter` | Converts identifier into a `User` object using `User.id`, ensuring the user exists before request handling. |
| `<ingredient:ingredient>` | Yes – `IngredientConverter` | Converts identifier into an `Ingredient` object using `Ingredient.id` for ingredient-specific operations. |

---

### Schema Validation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used JSON schema validation</strong>
</summary>
<bloquote>
Write a short description of your JSON schemas, including key decision making for choosing how to validate each field. 
</bloquote>
</details>

---

:pencil2: *Write your text here*

---

### Caching

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented server side caching</strong>
</summary>
<bloquote>
Explain your caching decisions here. Include an explanation for every GET method in your API, explaining what is cached (or why it is not cached), and how long is it cached (and why). If you are using manual cache clearing, also explain when it happens.
</bloquote>
</details>

---

:pencil2: *Write your text here*

---

### Authentication

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented authentication</strong>
</summary>
<bloquote>
Explain your authentication scheme here. Describe the authentication requirements for each resource in your API, and your reasoning for the decisions. In addition, provide a plan for how API keys will be distributed, even if the distribution is not currently implemented.
</bloquote>
</details>

---

:pencil2: *Write your text here*

---

# Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

---

# Resources allocation
| **Task** | **Student** | **Estimated time** |     |
| :------: | :---------: | :----------------: | --- |
|          |             |                    |     |
|          |             |                    |     |
|          |             |                    |     |
|          |             |                    |     |

