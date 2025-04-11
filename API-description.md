# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a WEB API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

:pencil2: The restaurant menu Web API (Project name Northern Light) offers restaurant chains the capability to digitize their food ordering systems. With the API, restaurant managers can add their menu items into a chain-wide database and delete menu items from the database on-demand. 

The API will serve these menu items onto a web-based user interface, which hungry customers can utilize to place food orders from their mobile phone. The interface allows customers to make delivery orders and table orders at a specific restaurant as they choose.

Individual restaurants will have an auxiliary service that lets the restaurant personnel know and inspect any food orders made to that specific restaurant.

A practical example of the APIs usage would be: Jack and Jill walk into a restaurant. They fire up an app or a web browser on their mobile phones and can look at the restaurant menu with descriptions and images of different menu items. They place their individual orders through the web-based interface, including their table number, and the restaurant personnel will receive the order. The restaurant personnel will prepare the order and serve it right to Jack and Jill’s table.

Another example would be: Jack has a fever and is stuck at home and hungry. He remembers the awesome food and customer experience he had at the restaurant from the previous example, and wants the same food for comfort. Jack fires up the same app or web browser interface and places the order, this time specifying a home delivery to his address. The restaurant personnel receive the order, prepare the food, and have the food delivered to Jack’s home.


---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

:pencil2: The API allows restaurants to manage their menus. Restaurant personnel can effortlessly keep their menus up-to-date on all clients, or other services, using their menu through the API. E.g. a restaurant comes up with a new delicious recipe they wish to offer their customers. The restaurant can add this new food item to their menu through the API, including a description of the food and an image of the food.


The API additionally allows restaurants to keep track of the food order flow. A customer can place an order, and the restaurant personnel will receive a notification of a new pending order. The restaurant personnel can change the status of the order from pending to preparing when it is being prepared, and then change the status to "Ready for Delivery" and "Delivered" when the time comes. 

[[https://github.com/Zippo00/GET-Food/blob/main/wiki-content/imgs/GET-Food.png]]
---

## API uses
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

:pencil2: 
Client: A Web UI that end-users and restaurant personnel can use to easily use the functionalities of the API (make food orders, keep menu up-to-date, keep track of order flow)

Service: A financial service used by a restaurant to manage financials of the restaurant can utilize our API to receive receipts of sold items.



## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---



:pencil2: [OpenMenu API](https://openmenu.com/api/) offers a similar type of API. The OpenMenu API provides access to a database that contains details about different restaurants, meal ingredients, deals or specials for restaurants, ... etc. For example, if you want to search for a certain menu item or a restaurant in a specific location, you would use the "https://openmenu.com/api/v2/search.php?key=[API_KEY] + parameters" endpoint. 

The API is pure REST, as it only allows users to fetch data from a database.

For example, [this repository](https://github.com/hr-xmen/hr-xmen) uses OpenMenu API to fetch data from OpenMenu's database. I did not try to setup the client to see how the data is utilized, but this code snippet from the repository tells us that OpenMenu API is somehow involved:

```
module.exports = {
  getMenuItems: (food, postal_code, country) => {
    const options = {
      method: 'GET',
      url: 'https://openmenu.com/api/v2/search.php',
      qs: {
        key: process.env.OPENMENU_KEY,
        s: food,
        postal_code: postal_code,
        country: country,
        mi: 2,
      },
      useQuerystring: true,
    };
    return request(options)
      .then((result) => {
        if (JSON.parse(result).response.result.errors) {
          throw JSON.parse(result).response.result.errors[0];
        }
        result = JSON.parse(result).response.result.items;
        result = _.uniq(result, false, (item) => {
          return item.address_1;
        });
        return result;
      })
      .catch((err) => {
        throw `openmenu api: ${err}`;
      })
  },
}
```


 Without going too in depth into their services and taking a look at a specific API endpoint, [search](https://openmenu.com/api/docs/search.php), the API seems to be pure REST. This can be determined from the API description: “This is where it all starts by providing the results customers need for locating restaurants, menus and menu items. Search is unlike other APIs as we use our propriatry algorithms to generate a feed of interesting results.
It all starts from search.”. As well as by taking a look at the API parameters and  return values.

---

## Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|DL1|Mikko Lempinen|~2hours| 
|||| 
|||| 
|||| 
|||| 