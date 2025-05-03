# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

**Each student should complete one different reflection section**

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section we would like that you reflect about the work you have done during the course.
<h3>SECTION GOALS:</h3>
<ul>
	<li>Reflect about own learning</li>
	<li>Feedback on course instruction</li>
</ul>
Reflection is individual, so each student must fill his/her own reflection section. 

</bloquote>

</details>


---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing the Analysis and Reflection section. More information in Lovelace return box for Final deadline.
</bloquote>

</details>

---

# Analysis and reflection

## Student name
---

Mohamed Al-Ajily
---
## Future Work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed

</bloquote>

</details>

---
To enhance the API, I would add authentication and role-based access control using JWTs to secure critical endpoints. Implementing pagination and filtering would improve performance and usability for large datasets like item or order listings. I’d also introduce a standardized error response format to make debugging easier for both developers and users. Adding HATEOAS links would help guide client navigation, and rate limiting would protect the API from abuse.

For the client application, I’d improve form validation to catch errors before they reach the server, and add real-time updates (via WebSockets) for tracking order status. Including user-friendly error messages, loading indicators, and an offline retry mechanism would significantly improve the user experience, especially in mobile or unstable network environments.

---

## Lessons learnt
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Discuss in this section the things that you would have done differently if you started the project after this course ends.

</bloquote>

</details>

---

If I were to start the project after completing this course, I would put more effort into planning the architecture and database design from the beginning to avoid reworking relationships and logic later. Although we used Swagger for documentation, I would have set it up even earlier to guide development and testing more efficiently. I’d also adopt Test-Driven Development (TDD) to build tests alongside the features, rather than adding them afterward. Lastly, I would structure the codebase with better separation of concerns to make it easier to scale and maintain long term.

---



## Comments about the project
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.

</bloquote>

</details>

---

As the backend developer of the project, the most challenging part was designing and implementing robust API endpoints that handled real-world scenarios, including invalid input and edge cases. Ensuring proper error handling and response formatting took time and careful planning, especially when dealing with database relationships like orders, items, and status history.

Although I didn’t write the unit tests myself, I made sure the API logic was solid and testable. One of my key contributions was using Postman extensively to manually test all endpoints and simulate realistic usage. I also shared these test cases with the team so they could experience the API directly and give feedback, which greatly improved integration and communication across the team.

The easiest part was setting up the Flask routes and using Swagger for documentation, which streamlined the development and testing process. Overall, this project deepened my understanding of API design, validation, and collaborative backend development.

---

## Comments about the course
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?


</bloquote>

</details>

---

This was my first time using Python, as I come from a Java development background and Javascript, and I found the course very helpful in getting started with backend development in Python. Flask was easy to pick up, and the hands-on project made it easier to learn by doing.

One improvement could be to provide more beginner-friendly examples for Python-specific tools and libraries, especially for those coming from other languages. Sometimes the setup instructions and exercises were a bit unclear.

What should not be changed is the project based learning approach. it’s effective and makes the course more engaging.

---

## Use of AI

---

I use GitHub Copilot occasionally during development to assist with writing boilerplate code and suggest function structures. It was helpful for speeding up repetitive tasks, but all logic and API design decisions were made by me manually.

---

## Resources allocation
|**Task** |**Estimated time**|
|:writing: |:6h:|
|||| 
|||| 
|||| 
|||| 
|||| 
