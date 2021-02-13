<div class="markdown-body">
              <h1>
<a id="user-content-important-information-for-deadline-2" class="anchor" href="#important-information-for-deadline-2" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Important information for Deadline 2</h1>
<p><img class="emoji" title=":bangbang:" alt=":bangbang:" src="https://camo.githubusercontent.com/9a88f5d66960628a0dc53b44cac86e15852628e53416071152262b7728125ceb/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323033632e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/203c.png">&nbsp;&nbsp;<strong>This chapter should be completed by Deadline 2</strong> <em>(see course information at <a href="http://lovelace.oulu.fi" rel="nofollow">Lovelace</a>)</em></p>
<hr>
<details open="">
<summary>
<img class="emoji" title=":bookmark_tabs:" alt=":bookmark_tabs:" src="https://camo.githubusercontent.com/efc0cb61510f3614387f55ca794dfa3068e790cad8649c177c9a542ed73b7215/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f31663464312e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/1f4d1.png">&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

In this section students must design and implement the database structure (mainly the data model).
<p>In this section you must implement:</p>
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<li>A simple testing showing that your ORM works as expected</li>
<ul>
</ul>
</ul>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>
<a id="user-content-section-goals" class="anchor" href="#section-goals" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
<li>Write tests</li>
</ol>
</details>
<hr>
<hr>
<details>
<summary>
<img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png">&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 9 points)</strong>
</summary>

You can get a maximum of 9 points after completing this section. More detailed evaluation is provided after each heading.

</details>
<hr>
<h1>
<a id="user-content-database-design-and-implementation" class="anchor" href="#database-design-and-implementation" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Database design and implementation</h1>
<h2>
<a id="user-content-database-design" class="anchor" href="#database-design" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Database design</h2>
<hr>
<details open="">
<summary>
<img class="emoji" title=":bookmark_tabs:" alt=":bookmark_tabs:" src="https://camo.githubusercontent.com/efc0cb61510f3614387f55ca794dfa3068e790cad8649c177c9a542ed73b7215/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f31663464312e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/1f4d1.png">&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below
<p>For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://dbdesigner.net" rel="nofollow"></a><a href="https://dbdesigner.net/" rel="nofollow">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool" rel="nofollow"></a><a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool" rel="nofollow">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/" rel="nofollow"></a><a href="https://dbdiffo.com/" rel="nofollow">https://dbdiffo.com/</a></p>

</details>
<hr>
<hr>
<details>
<summary>
<img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png">&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 3.25 points)</strong>
</summary>

You can get a maximum of <strong>3.25</strong> points after completing this section.
<ul>
<li>Design of database is coherent: <strong>1.0</strong>
</li>
<li>Each model and its attributes are named: <strong>0.5</strong>
</li>
<li>Details for attributes are provided (datatype, default value, characteristics etc.): <strong>0.5</strong>
</li>
<li>Foreign keys follow the relationship diagram from deadline 1: <strong>0.75</strong>
	<ul></ul>
</li>
		if necessary, you can update your diagram 
	</ul>

<li>Diagram with relations exist and present the foreign keys relations: <strong>0.5</strong>
</li>


</details>
<hr>
<p><img class="emoji" title=":pencil2:" alt=":pencil2:" src="https://camo.githubusercontent.com/01761955a23104c8daf85b84cc3ada68986f1d9f04a265bd2865fc6bc2d4babe/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323730662e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/270f.png"> <em>The table can have the following structure</em></p>
<table role="table">
<thead>
<tr>
<th align="center"><strong>Name</strong></th>
<th align="center"><strong>Type</strong></th>
<th align="center"><strong>Restrictions</strong></th>
<th align="center"><strong>Description</strong></th>
<th align="center"><strong>Characteristics</strong></th>
<th align="center"><strong>Links</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">Name of the attribute</td>
<td align="center">Attribute type</td>
<td align="center">Values that the type can take</td>
<td align="center">Description of the attribute</td>
<td align="center">Uniquenes, default...</td>
<td align="center">keys and foreign keys</td>
</tr>
<tr>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
</tr>
<tr>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
</tr>
<tr>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
</tr>
</tbody>
</table>
<p><img class="emoji" title=":pencil2:" alt=":pencil2:" src="https://camo.githubusercontent.com/01761955a23104c8daf85b84cc3ada68986f1d9f04a265bd2865fc6bc2d4babe/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323730662e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/270f.png"> <em>Do not forget to include a diagram presenting the relations</em></p>
<h2>
<a id="user-content-database-implementation" class="anchor" href="#database-implementation" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Database implementation</h2>
<hr>
<details>
<summary>
<img class="emoji" title=":computer:" alt=":computer:" src="https://camo.githubusercontent.com/e8a0f9d736cbe000d7f0e9f13fe714ec11fc5d65528f2ecc515ecc36beabc65b/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f31663462622e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/1f4bb.png">&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> of a database or the <var>.db file</var> (if you are using SQlite). You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>
<li>If you are using python, the requirements.txt file.</li> 
<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
		<li>Instruction on how to run the tests of your database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>
<p><strong>NOTE</strong>: Your code MUST be clearly documented.  Check Exercise 1 for examples on how to document the code.</p>
<p><strong> In addition, it should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong></p>

</details>
<hr>
<hr>
<details>
<summary>
<img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png">&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 3.25 points)</strong>
</summary>

<ul>
	<li>Instructions to set up the database and run the tests are provided in the README.md file: <strong>0.5</strong>
		<ul>
			<li>this means there should be no undocumented extra steps in running the code/tests!</li>
		</ul>
	</li>
	<li>All properties of the table in the previous section are implemented correctly in the model (using correct types...): <strong>0.75</strong>
</li>
	<li>All Relations are correctly implemented (<i>0.25</i> if 1 or 2 minor errors, <i>0</i> otherwise): <strong>0.5</strong>
</li>
	<li>The naming of the attributes and relations are self-descriptive and additional functions for the models (if any) are correctly documented (input/output): <strong>0.75</strong>
</li>
	<li>All models from design tables are implemented. All implemented models appear in the design tables: <strong>0.75</strong>
</li>
</ul>
</details>
<hr>
<p><img class="emoji" title=":pencil2:" alt=":pencil2:" src="https://camo.githubusercontent.com/01761955a23104c8daf85b84cc3ada68986f1d9f04a265bd2865fc6bc2d4babe/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323730662e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/270f.png"> <em>You do not need to write anything in this section, just complete the implementation.</em></p>
<h3>
<a id="user-content-database-testing" class="anchor" href="#database-testing" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Database testing</h3>
<hr>
<details>
<summary>
<img class="emoji" title=":computer:" alt=":computer:" src="https://camo.githubusercontent.com/e8a0f9d736cbe000d7f0e9f13fe714ec11fc5d65528f2ecc515ecc36beabc65b/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f31663462622e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/1f4bb.png">&nbsp;&nbsp;<strong>Software that must be included in the section</strong>
</summary>

<p>
In this course, showing that your code works is primarily your responsibility. Therefore we expect test cases that show that all of your methods work not just with correct parameters, but that they also handle error situations correctly. Tests should always cover the most common error scenarios that are easy to predict (e.g.foreign keys violations work correctly) 
</p>
<p>You should follow the testing methodologies shown in Exercise 1.</p>
<p>Some guidelines for the testing:</p>
<ul>
		<li>The code of the test MUST be commented indicating what are you testing in each case.</li>
		<li>For each model the test script should, at least:
			<ul>
				<li>Create a new instance of the model</li>
				<li>Retrieve an existing instance of the model (recommended trying with different filter options)</li>
				<li>Update an existing model instance (if update operation is supported by this model)</li>
				<li>Remove an existing model from the database</li>
				<li>Test that onModify and onDelete work as expected</li>
                <li>Test possible errors conditions (e.g. foreign keys violation or other situation where Integrity error might be raised)</li>
			</ul>
		</li>
</ul>
<li>We recommend to include a set of scripts to setup your database and run your test.</li>

</details>
<hr>
<hr>
<details>
<summary>
<img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png">&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 2.5 points)</strong>
</summary>

In this section you can get a maximum of <strong>2.5</strong> points.
<ul>
<li>Methods in the test are correctly documented (functionality of each method): <strong>1</strong>(<i>0.25</i> if not all covered / <i>0</i> if just a few are covered)</li>
<li>Each model is tested with each one of the 4 CRUD operations (create, read, update and delete). Ondelete and onModify behaviour should also be tested: <strong>1.0</strong> (<i>0.75</i> if few operations missing. <i>0.5</i> if one model not tested. <i>0</i> if more than one model not tested). 
	<ul>
		<li>In order to get full points, all CRUD methods should be tested for each model. For each model the script should, at least:
			<ul>
				<li>Create a new instance of the model</li>
				<li>Retrieve an existing instance of the model (recommended trying with different filter options)</li>
				<li>Update an existing model instance (if update operation is supported by this model)</li>
				<li>Remove an existing model instance from the database</li>
				<li>Additionally onModify and onDelete should be tested</li>
			</ul>
		</li>
	</ul>
</li>
<li>Test cases includes possible error situation (e.g. foreign key violation): <strong>0.5</strong>
</li>
<li>Tests run correctly: <strong>0.5</strong>
</li>
<li>The model implementation do not have errors. Note that course staff might do additional tests : <strong>0.5</strong>
</li>
</ul>

</details>
<p><img class="emoji" title=":pencil2:" alt=":pencil2:" src="https://camo.githubusercontent.com/01761955a23104c8daf85b84cc3ada68986f1d9f04a265bd2865fc6bc2d4babe/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323730662e706e67" height="20" width="20" align="absmiddle" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/270f.png"> <em>You do not need to write anything here. Just complete the implementation</em></p>
<hr>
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
<tr>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
</tr>
</tbody>
</table>