# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. </strong>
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

|  Resource name         | Resource url                 | Resource description                                    | Supported Methods             | Implemented |
|:----------------------:|:----------------------------:|:------------------------------------------------------:|:------------------------------:|:-----------:|
| Welcome                | `/`                          | Welcome message root endpoint                          | `GET`                          | ✅           |
| Items                 | `/items/`                    | Retrieve or create food items                          | `GET`, `POST`                  | ✅           |
| Single Item           | `/items/{item_id}`           | Access, update, or delete a specific item              | `GET`, `PUT`, `DELETE`         | ✅           |
| Images                | `/images/`                   | Upload and list images linked to items                 | `GET`, `POST`                  | ✅           |
| Single Image          | `/images/{image_id}`         | Retrieve or delete a specific image                    | `GET`, `DELETE`                | ✅           |
| Orders                | `/orders/`                   | Create a new order or list all orders                  | `GET`, `POST`                  | ✅           |
| Order Items           | `/order-items/`              | Add item(s) to an order                                | `POST`                         | ✅           |
| Order Items by Order  | `/order-items/{order_id}`    | Get all items associated with a specific order         | `GET`                          | ✅           |
| Order Status          | `/order-status/`             | Add a new status to an order                           | `POST`                         | ✅           |
| Order Status History  | `/order-status/{order_id}`   | Get all status updates for a specific order            | `GET`                          | ✅           |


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
			<li>The URL to access your API (usually <em>nameofapplication/api/version/</em>)=&gt; the path to your application.</li>
		</ul>
	</li>
</ol>
<em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>

<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). 
&nbsp;<strong>In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources. Always provide a link to the original source. This includes links to the course material.</strong>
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
Functional testing helped uncover several key issues in the API that were fixed as a result:

- Missing field validation: Some endpoints didn't originally return proper error messages when required fields were missing. Functional tests confirmed that these now return 400 Bad Request.

- Invalid base64 image input: Adding an image with malformed base64 data revealed weaknesses in validation logic, which was fixed after testing.

- Duplicate entries: Attempting to add items with duplicate names initially passed silently. Thanks to tests, conflict handling was implemented and now correctly returns 409 Conflict.

- Non-existent resource handling: Several endpoints returned unclear or inconsistent responses when accessing resources that didn’t exist. After testing, these now return consistent 404 Not Found errors.

- Invalid UUIDs: Some endpoints didn’t properly handle malformed or invalid UUIDs. Functional tests helped identify and correct this by ensuring proper input parsing and validation.

Overall, functional testing ensured correct status codes, robust error handling, and better input validation across the API.

---

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in these three principles: <strong>Addressability, Uniform interface, Statelessness</strong>. Provide examples (e.g. how does each HTTP method work in your API). Note that Connectedness will be addressed in more depth in Deadline 4.
</bloquote>

</details>

---

Our API conforms to core REST principles in the following ways:

Addressability
Each resource in the system is accessible via a unique URL. This makes the resources addressable and easy to interact with via standard HTTP methods.

Examples:

- POST /orders/ – Create a new order

- GET /order-items/<order_id>/items – Fetch all items linked to a specific order

- GET /order-status/<order_id> – Retrieve the full status history for a given order

Uniform Interface
The API consistently uses HTTP methods to represent CRUD operations:

- GET – Retrieve data (e.g., GET /orders/, GET /items/)

- POST – Create resources (e.g., POST /order-items/)

- PUT – Update resources (where implemented)

- DELETE – Remove resources (e.g., DELETE /items/<item_id>)

Filtering is also possible via query parameters:

- GET /order-status/?status=delivered – Retrieve all orders with status “delivered”

Statelessness
Each API request is self-contained and includes all required information. The server does not store client session state between requests, which improves scalability and decouples the client from the server.

POST /order-items/
{
  "order_id": "abc123",
  "item_id": "xyz789",
  "quantity": 2
}
This request includes all the necessary context to process it independently.

---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each.
</bloquote>

</details>

### Database Unit Tests

---

There is the possibility to run database unit tests, which cover most of the database code, except the population script, they check for foreign key and datatype constraints.

---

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

:pencil2: *Write your text here*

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

The Json Schemas and thei validation directly follow the implementation in the database and try to cover as many constraints as possible trhough th scheme validation. Specifically checking for the Type entered in the Json or allowing only values greater than 1 for quantity. The required section follows which values can and cannot be null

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

We chose not to implement caching in our application because the data involved—such as food availability, prices, and orders—is frequently updated and needs to reflect real-time changes. Implementing caching in such a dynamic environment could lead to stale or inconsistent data being served to users, which would negatively impact the ordering experience. Additionally, the application's current scale and performance requirements do not yet justify the complexity of adding and maintaining a caching layer.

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

## Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|API Unit Tests|Mikko Lempinen|~8 hrs| 
|Json Schema Validation|Lukas Hoffmann|~1,5 hrs| 
|Wiki Documentation|Lukas Hoffmann|0,5 hrs| 
|Backend / API implementation|Mohamed Al-Ajily|+30 hrs|
|Wiki Documentation|Mohamed Al-Ajily|1 hrs| 



