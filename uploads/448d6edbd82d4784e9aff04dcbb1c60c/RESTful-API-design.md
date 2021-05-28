# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this chapter, the students&nbsp;<strong>must design the RESTful API.The minimum requirements are summarized in the&nbsp;<a href="">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. Note that if you do not meet Minimum Requirements this section wont be evaluated.</strong>

<h3>SECTION GOALS: </h3>
<ul>
<li>Understand REST principles</li>
<li>Understand connectedness and/or hypermedia</li>
<li>Design a small API</li>
<li>Write API documentation</li>
</ul>

<p>
	You have two options:
		<ol>
			<li>Implement the API using a non-hypermedia format (RESTful CRUD). In this case, it is mandatory that all your resources are connected. <strong>You cannot get full points in this section if you do not design your API using an hypermedia format</strong></li>
			<li>Using an hypermedia format. Lots of examples provided in Exercise 2. You can get full points. In this case you need to clearly include in the documentation a profile with link relations and semantic descriptors.</li>
		</ol>

</p>

<strong>The recommended step-by-step process &nbsp;is:</strong>
<ol>
<li><strong>Identify all the resources</strong>&nbsp;to be exposed by the Web API. To that end, students should make an abstraction of the concepts defined in section 1. Be aware that a one-to-one mapping between the resources and the concepts defined in section 1 is not usually the best option. Sometimes it is better to pack several concepts in the same resource.</li>
<li><strong>Establish the resource hierarchy and assign a URI to each resource.</strong></li>
<li>Establish relations and possible actions among resources.&nbsp;<strong>Create the state diagram of your API.</strong></li>
<li><strong>Expose</strong>&nbsp;each one of the resources&nbsp;<strong>to the uniform interface</strong>.</li>
<li><strong>Design the resource representation using adequate format. </strong><br />
<ol>
<li>Define the media type and its extension (if any)</li>
<li>Define the profiles (if you are using an hypermedia format). Try to reuse existing profiles as much as possible. For instance, utilize schemas defined in <a href="http://schema.org/docs/schemas.html">schemas.org</a>.
<li>Do not forget to include the format of the requests. If you are using hypermedia format and the media type does not define the format of the requests, they must be defined in the profile. Otherwise, the request formats must be defined in the documentation.</li>
<ul>
</ul>
</li></ol></li>
<li><strong>Define protocol attributes</strong>: headers, possible response codes ... must be clearly specified both for requests and responses.</li>
<li>Define the&nbsp;<strong>error conditions</strong>. When errors are triggered?
<ul>
<li>Define the format of each HTTP error response, including message body, status code and headers.&nbsp;</li>
<li>It is recommended to use a hypermedia type for the response. <a href="http://soabits.blogspot.no/2013/05/error-handling-considerations-and-best.html">This blog post</a> contains some good recommendations.</li></ul></li></ol>

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 25 points)</strong>
</summary>

<bloquote>
You can get a maximum of 25 points after completing this section. More detailed evaluation is provided after each heading.
</bloquote>

</details>

---

# RESTful API design

## Resources and relations
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<ol>
<li>Fill the table below with a description of the API resources</li>
<li>Include a state diagram of your application, in which each resource is a state. Describe also the state transitions. To build this diagram you should reuse the diagram created in DL1. You can use online tools such as <a href="https://www.draw.io/">draw.io or <a href="https://www.lucidchart.com/">lucidchart</a> to create the diagrams. You have an example in the following image</li>
</ol>
<img src="uploads/448d6edbd82d4784e9aff04dcbb1c60c/Forum_state_diagram.png"></img>


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 2.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 2.5 points after completing this section.

<ul>
	<li>Resource table with URLs and short descriptions is provided: <strong>0.5</strong></li>
	<li>State diagram with transitions exists (see below): <strong>0.5</strong></li>
	<li>State diagram follows relationships from DL1: <strong>0.5</strong></li>
	<li>State diagram is correct, states make sense, transitions are clear and all possible transitions documented: <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---

:pencil2:  
|  Resource name       | Resource url | Resource description |
|:-------------------: |:------------:|:--------------------:|
|contents              |     api/contents                      | access all the movies             |
|content               |     api/contents/{content}            | access individual resource                  |
|Genres                |     api/genres                       | access all the genres (useful for admin) |
|Content Genres        |api/contents/{content}/genres          | access genres for individual content |
|Genre                 |     api/genres/{genre}                | access individual genres |
|profiles              | api/profiles                           | access all the profiles (for admin) |
|profile               |api/profiles/{profile} | access individual profile|
|favorites              |api/users/{user}/favorites | access favorites of a user|

<b>add text </b>


:pencil2: 
<img src="uploads/448d6edbd82d4784e9aff04dcbb1c60c/pwp.png"></img>



## Uniform interface

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Fill the following table with a description of how your resources are exposed to the uniform interface (GET, PUT/PATCH, POST and DELETE methods). You must describe the action executed in each request.  For example, a GET request to the URL /messages/{message_id} "gets the body and the title of a specific message".

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 0.75 point)</strong>
</summary>

<bloquote>
You can get a maximum of 0.75 points after completing this section.
<ul>
<li>The uniform interface shows all possible requests and actions are described for each: <strong>0.75</strong></li>
</ul>
</bloquote>

</details>

___

:pencil2: *This table might serve you as a guide*


|     **Methods**    | **URL**|**Location**| 
|:------: |:------:|:-----:|
| POST      | api/contents                                | App\Http\Controllers\ContentController@store                |
| GET       | api/contents                                | App\Http\Controllers\ContentController@index                |
| DELETE    | api/contents/{content}                      | App\Http\Controllers\ContentController@destroy              |
| PUT  | api/contents/{content}                      | App\Http\Controllers\ContentController@update               |
| GET  | api/contents/{content}                      | App\Http\Controllers\ContentController@show                 |
| PUT       | api/contents/{content}/genres               | App\Http\Controllers\ContentGenreController@update          |
| GET  | api/contents/{content}/genres               | App\Http\Controllers\ContentGenreController@index           |
| POST      | api/contents/{content}/ratings              | App\Http\Controllers\RatingController@store                 |
| GET  | api/contents/{content}/ratings              | App\Http\Controllers\RatingController@index                 |
| PUT | api/contents/{content}/ratings/{rating}     | App\Http\Controllers\RatingController@update                |
| GET  | api/documentation                           | L5Swagger\Http\Controllers\SwaggerController@api            |
| GET  | api/genres                                  | App\Http\Controllers\GenreController@index                  |
| POST      | api/genres                                  | App\Http\Controllers\GenreController@store                  |
| GET  | api/genres/{genre}                          | App\Http\Controllers\GenreController@show                   |
| PUT | api/genres/{genre}                          | App\Http\Controllers\GenreController@update                 |
| DELETE    | api/genres/{genre}                          | App\Http\Controllers\GenreController@destroy                |
| POST      | api/login                                   | App\Http\Controllers\LoginController@login                  |
| POST      | api/logout                                  | App\Http\Controllers\LoginController@logout                 |
| POST      | api/profiles                                | App\Http\Controllers\ProfileController@store                |
| GET  | api/profiles/{profile}                      | App\Http\Controllers\ProfileController@show                 |
| PUT | api/profiles/{profile}                      | App\Http\Controllers\ProfileController@update               |
| DELETE    | api/profiles/{profile}                      | App\Http\Controllers\ProfileController@destroy              |
| GET | api/users/{user}/favorites | App\Http\Controllers\FavoritesController@index |
| POST | api/users/{user}/favorites | App\Http\Controllers\FavoritesController@store |
| DELETE | api/users/{user}/favorites/{favorite} | App\Http\Controllers\FavoritesController@destroy |
| POST      | api/register                                | App\Http\Controllers\RegisterController@register            |
| GET  | api/search                                  | App\Http\Controllers\SearchController@search                |
| GET  | api/test-login                              | App\Http\Controllers\LoginController@test                   |
| PUT       | api/update-password                     | App\Http\Controllers\ProfileController@updatePassword       |

## API design

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<p>Use any of the tools presented in Exercise 2 (e.g. Apiary) to document the API. Follow the format specified in that exercise also.
You can take the <a href="http://docs.tvflix.apiary.io/">TVflix service REST API</a> or <a href="https://cryptotrading.docs.apiary.io/#">Cryptotrading API</a>(created by previous year students) as a model. 


For all resources you must cover:
<ul>
<li>The possible HTTP methods exposed by this resource</li>
<li>The headers in the request and responses</li>
<li>The media type utilized (in the response Content-Type header). If you are utilizing your own media-type you must describe it in the section Own media type implementation.</li>
<li>If you are using an hypermedia type you must provide the profile utilized, including. 
<ul>
<li>Link relations. Include methods and format of the requests if they are defined in the media type. Use as much as possible IANA defined relations.</li>
<li>Semantic descriptors. If you utilize a descriptor used in some other profile (e.g. <a href="http://schema.org/docs/schemas.html">schema.org</a>) provide the link. </li>
<li>If you are extending other profiles, do not forget to link to the extended profile.</li></ul></li>
<li>The format of the HTTP response body, providing a clear example. If necessary, comment the example.</li>
<li>The format of the HTTP request body (just for PUT/POST), providing a clear example. If necessary, comment the example.</li>
<li>The error conditions, status code and format of the error response, providing a clear example.</li></ul>

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 13.75 points)</strong>
</summary>

<bloquote>
You can get a maximum of 13.75 points in this section:
<ul>
<li> You are using a hypermedia API: <strong>3.0</strong></li>
<li>Each request has the correct media type: <strong>0.5</strong></li>
<li>The media type is used according to its specification: <strong>1.0</strong></li>
<li>Link relations are described (either in the profile for hypermedia types, or in the resource documentation for the CRUD approach): <strong>1.0</strong>
	<ul>
		<li>Do not forget you can use link relations from <a href="http://www.iana.org/assignments/link-relations/link-relations.xhtml">http://www.iana.org/assignments/link-relations/link-relations.xhtml</a></li>
	</ul>
</li>
<li>Attributes are clearly explained ( either in the profile - for hypermedia types - or in the resource documentation - for the CRUD approach -): <strong>1.0</strong></li>
<li>Examples are provided for each request: <strong>0.5</strong></li>
<li>Examples provided for each request do not contain errors: <strong>0.5</strong></li>
<li>Examples are provided for each response: <strong>0.75</strong></li>
<li>Examples provided for each response do not contain errors: <strong>1.0</strong></li>
<li>Examples includes error responses <strong>0.25</strong></li>
<li>Examples provided in error responses do not contain errors <strong>0.5</strong></li>
<li>Examples provide all possible/reasonable error responses for each method <strong>0.5</strong></li>
<li>Examples have correct headers: <strong>0.5</strong></li>
<li>Profiles are linked in each response (only for hypermedia APIs, CRUD implementation receive 0 points in this section): <strong>0.5</strong></li>
<li>Examples use correct status codes: <strong>1.25</strong></li>
<li>Design is coherent: <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: <strong> <a href="http://18.196.196.249/api/documentation" target="_blank">Click here to see the documentation.</a></strong>
 


## REST conformance

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in the four principles: <strong>Addressability, Uniform interface, Connectedness, Statlessness</strong>

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 8.0 points)</strong>
</summary>

<bloquote>
You can get a maximum of 8.0 points in this section:
<ul>
	<li>The justification is clear and coherent, and shows an understanding of REST principles: <strong>2.0</strong></li>
	<li>The Api is addressable (no errors regarding addressability): <strong>1.0</strong></li>
	<li>The Api uses correctly the uniform interface: <strong>1.0</strong></li>
	<li>The Api does not hold state in the server: <strong>0.5</strong></li>
	<li>The different resources of the API are connected, that is there are not isolated resources: <strong>2.0</strong>
		<ul>
			<li>isolated resource is a resource that either is not linked to from anywhere, or doesn't contain links itself</li>
		</ul>
	</li>
	<li>Protocol semantics are clearly provided either by the response or by the profile (If you are using a CRUD API you won't get points in this section): <strong>1.5</strong></li>
</ul>

</bloquote>

</details>

---



:pencil2: REST is stateless. That means the communication between the server and the client contains all the information needed to perform a request. No session state is kept in the server, but entirely on the client's side. Since some of the resources require authentication, the client will be given a hash code to do so. The hash is stored in the database, and used to authenticate clients within each request, in order to check accessibility rights.

Uniform interface:
The project is entirely resource-based: each individual resource is defined in requests using URIs as identifiers.
Each response contains enough information to modify or delete the resource on the server (if the client has permission to do so)
Hypermedia as the Engine of Application State (HATEOAS):
Clients deliver the state via body contents, query-string parameters, request headers, and the requested URI. Services deliver the state to clients via body content, response codes, and response headers.

Connectedness:
The project uses Hypermedia, specifically Siren; every resource in the web service is reachable from the base resource by successive HTTP GET requests.

Addressability:
Every addressable unit carries an address/can be accessed via the URI. Each object can be accessed via its identifier, for example, the pattern /api/contents/{content} addresses the specific content; regarding the request method the action is determined: PUT will update the specific content, GET will show the specific content, while DELETE will unlink it from its dependencies and then mark it as deleted (using soft deletes).



## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Made resource relation diagram| Hadi Mir| 3 hrs| 
|tested APIs locally| Hadi Mir| 1 day| 
|edge case discussion with team | Hadi Mir| 5 hrs| 
|Planning&mapping the endpoints to the application|Arnold Ujhazi|16 hrs| 
|Researching documenting tools and adding Swagger with examples|Arnold Ujhazi|10 hrs|
|Documenting the project|Arnold Ujhazi|3 days|
