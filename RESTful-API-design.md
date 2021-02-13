<div class="markdown-body">
              <h1>
<a id="user-content-important-information-for-deadline-3" class="anchor" href="#important-information-for-deadline-3" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Important information for Deadline 3</h1>
<p><img class="emoji" title=":bangbang:" alt=":bangbang:" src="https://camo.githubusercontent.com/9a88f5d66960628a0dc53b44cac86e15852628e53416071152262b7728125ceb/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323033632e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/203c.png">&nbsp;&nbsp;<strong>This chapter should be completed by Deadline 3</strong> <em>(see course information at <a href="http://lovelace.oulu.fi" rel="nofollow">Lovelace</a>)</em></p>
<hr>
<details>
<summary>
<img class="emoji" title=":bookmark_tabs:" alt=":bookmark_tabs:" src="https://camo.githubusercontent.com/efc0cb61510f3614387f55ca794dfa3068e790cad8649c177c9a542ed73b7215/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f31663464312e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/1f4d1.png">&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

In this chapter, the students&nbsp;<strong>must design the RESTful API.The minimum requirements are summarized in the&nbsp;<a href="">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. Note that if you do not meet Minimum Requirements this section wont be evaluated.</strong>
<h3>
<a id="user-content-section-goals-" class="anchor" href="#section-goals-" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>SECTION GOALS: </h3>
<ul>
<li>Understand REST principles</li>
<li>Understand connectedness and/or hypermedia</li>
<li>Design a small API</li>
<li>Write API documentation</li>
</ul>
<p>
	You have two options:
		</p>
<ol>
			<li>Implement the API using a non-hypermedia format (RESTful CRUD). In this case, it is mandatory that all your resources are connected. <strong>You cannot get full points in this section if you do not design your API using an hypermedia format</strong>
</li>
			<li>Using an hypermedia format. Lots of examples provided in Exercise 2. You can get full points. In this case you need to clearly include in the documentation a profile with link relations and semantic descriptors.</li>
		</ol>

<p><strong>The recommended step-by-step process &nbsp;is:</strong></p>
<ol>
<li>
<strong>Identify all the resources</strong>&nbsp;to be exposed by the Web API. To that end, students should make an abstraction of the concepts defined in section 1. Be aware that a one-to-one mapping between the resources and the concepts defined in section 1 is not usually the best option. Sometimes it is better to pack several concepts in the same resource.</li>
<li><strong>Establish the resource hierarchy and assign a URI to each resource.</strong></li>
<li>Establish relations and possible actions among resources.&nbsp;<strong>Create the state diagram of your API.</strong>
</li>
<li>
<strong>Expose</strong>&nbsp;each one of the resources&nbsp;<strong>to the uniform interface</strong>.</li>
<li>
<strong>Design the resource representation using adequate format. </strong><br>
<ol>
<li>Define the media type and its extension (if any)</li>
<li>Define the profiles (if you are using an hypermedia format). Try to reuse existing profiles as much as possible. For instance, utilize schemas defined in <a href="http://schema.org/docs/schemas.html" rel="nofollow">schemas.org</a>.
</li>
<li>Do not forget to include the format of the requests. If you are using hypermedia format and the media type does not define the format of the requests, they must be defined in the profile. Otherwise, the request formats must be defined in the documentation.</li>
</ol>
<ul>
</ul>
</li>
</ol>
<li>
<strong>Define protocol attributes</strong>: headers, possible response codes ... must be clearly specified both for requests and responses.</li>
<li>Define the&nbsp;<strong>error conditions</strong>. When errors are triggered?
<ul>
<li>Define the format of each HTTP error response, including message body, status code and headers.&nbsp;</li>
<li>It is recommended to use a hypermedia type for the response. <a href="http://soabits.blogspot.no/2013/05/error-handling-considerations-and-best.html" rel="nofollow">This blog post</a> contains some good recommendations.</li>
</ul>
</li>

</details>
<hr>
<hr>
<details>
<summary>
<img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png">&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 25 points)</strong>
</summary>

You can get a maximum of 25 points after completing this section. More detailed evaluation is provided after each heading.

</details>
<hr>
<h1>
<a id="user-content-restful-api-design" class="anchor" href="#restful-api-design" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>RESTful API design</h1>
<h2>
<a id="user-content-resources-and-relations" class="anchor" href="#resources-and-relations" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Resources and relations</h2>
<hr>
<details>
<summary>
<img class="emoji" title=":bookmark_tabs:" alt=":bookmark_tabs:" src="https://camo.githubusercontent.com/efc0cb61510f3614387f55ca794dfa3068e790cad8649c177c9a542ed73b7215/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f31663464312e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/1f4d1.png">&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<ol>
<li>Fill the table below with a description of the API resources</li>
<li>Include a state diagram of your application, in which each resource is a state. Describe also the state transitions. To build this diagram you should reuse the diagram created in DL1. You can use online tools such as <a href="https://www.draw.io/" rel="nofollow">draw.io or </a><a href="https://www.lucidchart.com/" rel="nofollow">lucidchart</a> to create the diagrams. You have an example in the following image</li>
</ol>
<img src="uploads/448d6edbd82d4784e9aff04dcbb1c60c/Forum_state_diagram.png">

</details>
<hr>
<hr>
<details>
<summary>
<img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png">&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 2.5 points)</strong>
</summary>

You can get a maximum of 2.5 points after completing this section.
<ul>
	<li>Resource table with URLs and short descriptions is provided: <strong>0.5</strong>
</li>
	<li>State diagram with transitions exists (see below): <strong>0.5</strong>
</li>
	<li>State diagram follows relationships from DL1: <strong>0.5</strong>
</li>
	<li>State diagram is correct, states make sense, transitions are clear and all possible transitions documented: <strong>1.0</strong>
</li>
</ul>

</details>
<hr>
<p><img class="emoji" title=":pencil2:" alt=":pencil2:" src="https://camo.githubusercontent.com/01761955a23104c8daf85b84cc3ada68986f1d9f04a265bd2865fc6bc2d4babe/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323730662e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/270f.png"> <em>This table might serve you as a guide</em></p>
<table role="table">
<thead>
<tr>
<th align="center">Resource name</th>
<th align="center">Resource url</th>
<th align="center">Resource description</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">Resource Name 1</td>
<td align="center"></td>
<td align="center"></td>
</tr>
<tr>
<td align="center">Resource Name 2</td>
<td align="center"></td>
<td align="center"></td>
</tr>
</tbody>
</table>
<p><img class="emoji" title=":pencil2:" alt=":pencil2:" src="https://camo.githubusercontent.com/01761955a23104c8daf85b84cc3ada68986f1d9f04a265bd2865fc6bc2d4babe/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323730662e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/270f.png"> <em>Draw here your state machine diagram</em></p>
<h2>
<a id="user-content-uniform-interface" class="anchor" href="#uniform-interface" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Uniform interface</h2>
<hr>
<details>
<summary>
<img class="emoji" title=":bookmark_tabs:" alt=":bookmark_tabs:" src="https://camo.githubusercontent.com/efc0cb61510f3614387f55ca794dfa3068e790cad8649c177c9a542ed73b7215/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f31663464312e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/1f4d1.png">&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

Fill the following table with a description of how your resources are exposed to the uniform interface (GET, PUT/PATCH, POST and DELETE methods). You must describe the action executed in each request.  For example, a GET request to the URL /messages/{message_id} "gets the body and the title of a specific message".

</details>
<hr>
<hr>
<details>
<summary>
<img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png">&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 0.75 point)</strong>
</summary>

You can get a maximum of 0.75 points after completing this section.
<ul>
<li>The uniform interface shows all possible requests and actions are described for each: <strong>0.75</strong>
</li>
</ul>

</details>
<hr>
<p><img class="emoji" title=":pencil2:" alt=":pencil2:" src="https://camo.githubusercontent.com/01761955a23104c8daf85b84cc3ada68986f1d9f04a265bd2865fc6bc2d4babe/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323730662e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/270f.png"> <em>This table might serve you as a guide</em></p>
<table role="table">
<thead>
<tr>
<th align="center"></th>
<th align="center"><strong>GET</strong></th>
<th align="center"><strong>PUT</strong></th>
<th align="center"><strong>PATCH</strong></th>
<th align="center"><strong>POST</strong></th>
<th align="center"><strong>DELETE</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">Resource Name 1</td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
</tr>
<tr>
<td align="center">Resource Name 2</td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
</tr>
<tr>
<td align="center">Resource Name 3</td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
</tr>
<tr>
<td align="center">Resource Name 4</td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
</tr>
<tr>
<td align="center">Resource Name 5</td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
</tr>
</tbody>
</table>
<h2>
<a id="user-content-api-design" class="anchor" href="#api-design" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>API design</h2>
<hr>
<details>
<summary>
<img class="emoji" title=":bookmark_tabs:" alt=":bookmark_tabs:" src="https://camo.githubusercontent.com/efc0cb61510f3614387f55ca794dfa3068e790cad8649c177c9a542ed73b7215/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f31663464312e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/1f4d1.png">&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<p>Use any of the tools presented in Exercise 2 (e.g. Apiary) to document the API. Follow the format specified in that exercise also.
You can take the <a href="http://docs.tvflix.apiary.io/" rel="nofollow">TVflix service REST API</a> or <a href="https://cryptotrading.docs.apiary.io/#" rel="nofollow">Cryptotrading API</a>(created by previous year students) as a model. 
</p>
<p>For all resources you must cover:</p>
<ul>
<li>The possible HTTP methods exposed by this resource</li>
<li>The headers in the request and responses</li>
<li>The media type utilized (in the response Content-Type header). If you are utilizing your own media-type you must describe it in the section Own media type implementation.</li>
<li>If you are using an hypermedia type you must provide the profile utilized, including. 
<ul>
<li>Link relations. Include methods and format of the requests if they are defined in the media type. Use as much as possible IANA defined relations.</li>
<li>Semantic descriptors. If you utilize a descriptor used in some other profile (e.g. <a href="http://schema.org/docs/schemas.html" rel="nofollow">schema.org</a>) provide the link. </li>
<li>If you are extending other profiles, do not forget to link to the extended profile.</li>
</ul>
</li>
<li>The format of the HTTP response body, providing a clear example. If necessary, comment the example.</li>
<li>The format of the HTTP request body (just for PUT/POST), providing a clear example. If necessary, comment the example.</li>
<li>The error conditions, status code and format of the error response, providing a clear example.</li>
</ul>

</details>
<hr>
<hr>
<details>
<summary>
<img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png">&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 13.75 points)</strong>
</summary>

You can get a maximum of 13.75 points in this section:
<ul>
<li> You are using a hypermedia API: <strong>3.0</strong>
</li>
<li>Each request has the correct media type: <strong>0.5</strong>
</li>
<li>The media type is used according to its specification: <strong>1.0</strong>
</li>
<li>Link relations are described (either in the profile for hypermedia types, or in the resource documentation for the CRUD approach): <strong>1.0</strong>
	<ul>
		<li>Do not forget you can use link relations from <a href="http://www.iana.org/assignments/link-relations/link-relations.xhtml" rel="nofollow">http://www.iana.org/assignments/link-relations/link-relations.xhtml</a>
</li>
	</ul>
</li>
<li>Attributes are clearly explained ( either in the profile - for hypermedia types - or in the resource documentation - for the CRUD approach -): <strong>1.0</strong>
</li>
<li>Examples are provided for each request: <strong>0.5</strong>
</li>
<li>Examples provided for each request do not contain errors: <strong>0.5</strong>
</li>
<li>Examples are provided for each response: <strong>0.75</strong>
</li>
<li>Examples provided for each response do not contain errors: <strong>1.0</strong>
</li>
<li>Examples includes error responses <strong>0.25</strong>
</li>
<li>Examples provided in error responses do not contain errors <strong>0.5</strong>
</li>
<li>Examples provide all possible/reasonable error responses for each method <strong>0.5</strong>
</li>
<li>Examples have correct headers: <strong>0.5</strong>
</li>
<li>Profiles are linked in each response (only for hypermedia APIs, CRUD implementation receive 0 points in this section): <strong>0.5</strong>
</li>
<li>Examples use correct status codes: <strong>1.25</strong>
</li>
<li>Design is coherent: <strong>1.0</strong>
</li>
</ul>

</details>
<hr>
<p><img class="emoji" title=":pencil2:" alt=":pencil2:" src="https://camo.githubusercontent.com/01761955a23104c8daf85b84cc3ada68986f1d9f04a265bd2865fc6bc2d4babe/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323730662e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/270f.png"> <strong>Include here the link to the hypermedia API documentation </strong></p>
<h2>
<a id="user-content-rest-conformance" class="anchor" href="#rest-conformance" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>REST conformance</h2>
<hr>
<details>
<summary>
<img class="emoji" title=":bookmark_tabs:" alt=":bookmark_tabs:" src="https://camo.githubusercontent.com/efc0cb61510f3614387f55ca794dfa3068e790cad8649c177c9a542ed73b7215/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f31663464312e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/1f4d1.png">&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

Explain briefly how your API meets REST principles. Focus specially in the four principles: <strong>Addressability, Uniform interface, Connectedness, Statlessness</strong>

</details>
<hr>
<hr>
<details>
<summary>
<img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png">&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 8.0 points)</strong>
</summary>

You can get a maximum of 8.0 points in this section:
<ul>
	<li>The justification is clear and coherent, and shows an understanding of REST principles: <strong>2.0</strong>
</li>
	<li>The Api is addressable (no errors regarding addressability): <strong>1.0</strong>
</li>
	<li>The Api uses correctly the uniform interface: <strong>1.0</strong>
</li>
	<li>The Api does not hold state in the server: <strong>0.5</strong>
</li>
	<li>The different resources of the API are connected, that is there are not isolated resources: <strong>2.0</strong>
		<ul>
			<li>isolated resource is a resource that either is not linked to from anywhere, or doesn't contain links itself</li>
		</ul>
	</li>
	<li>Protocol semantics are clearly provided either by the response or by the profile (If you are using a CRUD API you won't get points in this section): <strong>1.5</strong>
</li>
</ul>

</details>
<hr>
<p><img class="emoji" title=":pencil2:" alt=":pencil2:" src="https://camo.githubusercontent.com/01761955a23104c8daf85b84cc3ada68986f1d9f04a265bd2865fc6bc2d4babe/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323730662e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/270f.png"> <em>Write here your text</em></p>
<h2>
<a id="user-content-resources-allocation" class="anchor" href="#resources-allocation" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Resources allocation</h2>
<table role="table">
<thead>
<tr>
<th align="center"><strong>Task</strong></th>
<th align="center"><strong>Student</strong></th>
<th align="center"><strong>Estimated time</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
</tr>
<tr>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
</tr>
<tr>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
</tr>
<tr>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
</tr>
</tbody>
</table>