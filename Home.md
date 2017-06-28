## Welcome to my project wiki!

![](https://i1.wp.com/www.knowingforsure.com/wp-content/uploads/2013/11/Knowledge.jpg?resize=350%2C200)

**Problem Statement** - Develop a Single page application that would allow users to search for Food trucks (based on the geography) and recipes (based on parameters such as cuisine, course, or ingredients).
***

**Description**- "unnamed project" is a Stand Alone Application that helps the users to find nearby Food trucks based on geography and lists the food they serve. The application allows users to search for food recipes based on the course, cuisine, and/or ingredients.

The users can save these recipes and their favorite food truck information, rate them, and also provide comments/suggestions. Additionally, users can follow another user - provides a one stop shop to follow foodies for their reviews on food and restaurants and chefs for their new recipes and kitchen hacks are most sought after by the users.
***

**Domain Objects**:
1. Recipes - The recipes that the user can view/save/rate
2. Food Truck - The Food Truck information that the user can view/save/rate
3. Rating - The number of stars that a Domain object can be given
4. Favorites - The list of favorites saved by the user

***
**Human Users**:

_Admin_
* can add users/comments
* can view the list of users
* can update the details pertaining to the user/comments
* can delete the details of a user/comments

_General User_
* can search for food truck or recipe information
* can save their favorite recipe or food truck details
* can rate/comment on the derived information

***
**Relationships between users**:
* General User - Can follow another user (or multiple users)
* Admin - create/delete access to users

***

**Relationships between domain objects**:
* Favourites- Combination of Food truck and recipe information put together as a list (one to many)
* Recipe/Food truck - Can be a part of favorite/favorites (many to many)
***

**Production Environment**:

The application can be accessed using the following link : https://webdev-summer-17.herokuapp.com/project/index.html#!/

***

**Pre-Configured Admin and User Credentials**:

_Admin_
* Username : 
* Password : 

_User_
* Username : 
* Password : 
***