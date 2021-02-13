<div class="markdown-body">
              <h1>
<a id="user-content-important-information-for-deadline-4" class="anchor" href="#important-information-for-deadline-4" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Important information for Deadline 4</h1>
<p><img class="emoji" title=":bangbang:" alt=":bangbang:" src="https://camo.githubusercontent.com/9a88f5d66960628a0dc53b44cac86e15852628e53416071152262b7728125ceb/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323033632e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/203c.png">&nbsp;&nbsp;<strong>This chapter should be completed by Deadline 4</strong> <em>(see course information at <a href="http://lovelace.oulu.fi" rel="nofollow">Lovelace</a>)</em></p>
<hr>
<details>
<summary>
<img class="emoji" title=":bookmark_tabs:" alt=":bookmark_tabs:" src="https://camo.githubusercontent.com/efc0cb61510f3614387f55ca794dfa3068e790cad8649c177c9a542ed73b7215/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f31663464312e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/1f4d1.png">&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

In this section you must implement the RESTful API designed in the previous section. <strong>The minimum requirements are summarized in the&nbsp;<a href="">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. </strong>
<h3>
<a id="user-content-chapter-goals" class="anchor" href="#chapter-goals" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>CHAPTER GOALS</h3>
<ul>
<li>Implement a RESTful API</li>
<li>Write tests for the API</li>
</ul>

</details>
<hr>
<hr>
<details>
<summary>
<img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png">&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 18 points)</strong>
</summary>

You can get a maximum of 18 points after completing this section. More detailed evaluation is provided after each heading.

</details>
<hr>
<h1>
<a id="user-content-restful-api-implementation" class="anchor" href="#restful-api-implementation" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>RESTful API implementation</h1>
<h2>
<a id="user-content-list-of-implemented-resources" class="anchor" href="#list-of-implemented-resources" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>List of implemented resources</h2>
<hr>
<details>
<summary>
<img class="emoji" title=":bookmark_tabs:" alt=":bookmark_tabs:" src="https://camo.githubusercontent.com/efc0cb61510f3614387f55ca794dfa3068e790cad8649c177c9a542ed73b7215/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f31663464312e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/1f4d1.png">&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

A list of all implemented resources. Consider that not all resources that you have designed must be implemented.&nbsp; The minimum requirements are summarized in the Minimum requirements section from the Project work assignment. <em>You can use a table similar to the one you used to explain the uniform interface. <em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>
</em>
</details>
<hr>
<hr>
<details>
<summary>
<img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png">&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 0.5 points)</strong>
</summary>

	In this section you can get a maximum of 0.5 points.
	<ul>
		<li>The table clearly shows which resources are implemented, and what requests they support: <strong>0.5</strong>
</li>
	</ul>

</details>
<hr>
<p><img class="emoji" title=":pencil2:" alt=":pencil2:" src="https://camo.githubusercontent.com/01761955a23104c8daf85b84cc3ada68986f1d9f04a265bd2865fc6bc2d4babe/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323730662e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/270f.png"> <em>Write here your text</em></p>
<h2>
<a id="user-content-resources-implementation" class="anchor" href="#resources-implementation" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Resources implementation</h2>
<details>
<summary>
<img class="emoji" title=":computer:" alt=":computer:" src="https://camo.githubusercontent.com/e8a0f9d736cbe000d7f0e9f13fe714ec11fc5d65528f2ecc515ecc36beabc65b/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f31663462622e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/1f4bb.png">&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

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
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 3 for examples on how to document the code.
&nbsp;<strong>In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources</strong>

</details>
<hr>
<hr>
<details>
<summary>
<img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png">&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 5.5 points)</strong>
</summary>

In this section you can get a maximum of <strong>5.5</strong> points:
<ul>
	<li>Instructions to set up the API and run the tests are provided in the <a href="http://readme.md/" rel="nofollow">README.md</a> file: <strong>1.0</strong>
		<ul>
			<li>this means there should be no undocumented extra steps in running the code/tests!</li>
		</ul>
	</li>
	<li>The code has clear structure and naming for variables and methods: <strong>1.0</strong>
</li>
	<li>You have clearly marked which parts of the code are your own work and which have been borrowed: <strong>0.5</strong>
</li>
	<li>Each method's functionality is described in its documentation: <strong>1.0</strong>
</li>
	<li>Documentation for auxiliar functions(if any) have correct input / output description: <strong>0.5</strong>
</li>
	<li>Implementation matches the design of the previous section: <strong>1.5</strong> (<i>0.75</i> if there are minor mismatch (e.g. missing parameters, wrong header...), <i>0</i> if several calls differ)</li>
</ul>

</details>
<hr>
<p><img class="emoji" title=":pencil2:" alt=":pencil2:" src="https://camo.githubusercontent.com/01761955a23104c8daf85b84cc3ada68986f1d9f04a265bd2865fc6bc2d4babe/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323730662e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/270f.png"> <em>You do not need to write anything in this section, just complete the implementation.</em></p>
<h3>
<a id="user-content-restful-api-testing" class="anchor" href="#restful-api-testing" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>RESTful API testing</h3>
<details>
<summary>
<img class="emoji" title=":computer:" alt=":computer:" src="https://camo.githubusercontent.com/e8a0f9d736cbe000d7f0e9f13fe714ec11fc5d65528f2ecc515ecc36beabc65b/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f31663462622e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/1f4bb.png">&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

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
<p>Remember that you MUST implement a functional testing suite. A detailed description of the input / output in the a REST client plugin.</p>
<p>As with the database tests, in this section it is your responsibility that your API handles requests correctly. All of the example requests in your API documentation should work, and your API must give the responses from your documentation. You also need to show that invalid requests are properly handled, and that the responses match those in the documentation.
</p>
</details>
<hr>
<hr>
<details>
<summary>
<img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png">&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 12 points)</strong>
</summary>

In this section you can get a maximum of <strong>12</strong> points:
<ul>
	<li>Test cases run correctly: <strong>1.0</strong>
</li>
	<li>Test coverage &gt;=96%: <strong>3.0</strong> (<i>2.0</i> if coverage between 91% and 95%, <i>1.0</i> if coverage between 85% and 90%,<i>0</i> otherwise)</li>
	<li>Test cases cover all predictable error scenarios (various invalid requests) for all methods:<strong>3.0</strong>
</li>
	<li>Test output clearly describes the testing process for each case: <strong>1.0</strong>
</li>
	<li>The interface works as intended (i.e. we don't find any errors. ) Errors will diminish this grade: <strong>4.0</strong>
</li>
	<li>NOTE: In group with 4 people we will be more strict when assigning grades in this section.</li>
</ul>

</details>
<hr>
<p><img class="emoji" title=":pencil2:" alt=":pencil2:" src="https://camo.githubusercontent.com/01761955a23104c8daf85b84cc3ada68986f1d9f04a265bd2865fc6bc2d4babe/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323730662e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/270f.png"> <em>You do not need to write anything in this section, just complete the implementation.</em></p>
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