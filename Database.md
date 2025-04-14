# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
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

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---

*Table Item*

In this table the food items, which the restaurant wants to display on the website are stored and with them is the corresponding information, except their images.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|varchar(36)|[UUID](https://datatracker.ietf.org/doc/html/rfc4122) of version 4|Identifier of an item|default random value, unique, not nullable|primary key| 
|name|varchar(32)|any|the name of a food item|not nullable|-| 
|price|Float|-|the price of an item|not nullable|-| 
|description|varchar(256)|any|the item's description|nullable|-| 

*Table Image*

In this table the corresponding images of an item are stored, with their name and data, while this is a one to many (1:n) relationship.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:-------:|:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|varchar(36)|[UUID](https://datatracker.ietf.org/doc/html/rfc4122) of version 4|identifier|no default, unique, not nullable|primary key| 
|name|varchar(32)|any|the images name|not nullable|-| 
|data|BLOB|-|the binary data of the image|not nullable|-| 
|item_id|varchar(36)|[UUID](https://datatracker.ietf.org/doc/html/rfc4122) of version 4|Identifier of an item|no default, not nullable|foreign key (item.id);ON DELETE/UPDATE CASCADE| 

*Table Order*

In this the general information of an order is stored.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:-------:|:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|varchar(36)|[UUID](https://datatracker.ietf.org/doc/html/rfc4122) of version 4|identifier|random default, unique, not nullable|primary key| 
|customer_name|varchar(64)|any|the costumers name|not nullable|-| 
|created_at|DateTime|-|the date of creation|default: current time, not nullable|-| 

*Table Order_status*

In this table the status changes of an order are stored. This is a one to many (1:n) relationship with order.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:-------:|:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|varchar(36)|[UUID](https://datatracker.ietf.org/doc/html/rfc4122) of version 4|identifier|random default, unique, not nullable|primary key| 
|order_id|varchar(36)|[UUID](https://datatracker.ietf.org/doc/html/rfc4122) of version 4|identifier of corr order|no default, not nullable|foreign key (order.id); ON DELETE/UPDATE CASCADE| 
|status|varchar(64)|"pending"/"preparing"/"ready for delivery"/"delivered"|the status change of the order|not nullable|-| 
|updated_at|DateTime|-|the time, where the status change happened|default: current time, not nullable|-| 

*Table Orderitem*

This table links an order and it's items together. This is a many to one (n:1) relationship with order, as well as item.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:-------:|:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|varchar(36)|[UUID](https://datatracker.ietf.org/doc/html/rfc4122) of version 4|identifier|random default value, unique, not nullable|primary key|
|order_id|varchar(36)|[UUID](https://datatracker.ietf.org/doc/html/rfc4122) of version 4|identifier of corr order|not nullable|foreign key (order.id); ON DELETE/UPDATE CASCADE| 
|item_id|varchar(36)|[UUID](https://datatracker.ietf.org/doc/html/rfc4122) of version 4|identifier of ordered item|not nullable|foreign key (item.id); ON DELETE/UPDATE CASCADE| 
|quantity|Integer|>0|the items quantity|default: 1, not nullable|-| 

*ORM-Diagramm*

![ORM-Diagramm](https://github.com/Zippo00/GET-Food/blob/main/wiki-content/imgs/orm_getFood.png)

--- 

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

## Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

---

## Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Design|Lukas Hoffmann|~4h| 
|Implementation|Lukas Hoffmann|~21h| 
|Wiki/Documentation|Lukas Hoffmann|~5h| 
|DB Unit Tests|Lukas Hoffmann|6h| 
|||| 