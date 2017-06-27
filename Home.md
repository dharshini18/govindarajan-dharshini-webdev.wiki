## Welcome to my project wiki!

![](https://i1.wp.com/www.knowingforsure.com/wp-content/uploads/2013/11/Knowledge.jpg?resize=350%2C200)

**Problem Statement** - Create a Single page application that would allow users to search for Food trucks (based on the geography) or search for recipes based on parameters such as cuisine, course or ingredients.
***

**Description**- The "unnamed" project is planned to be a Stand Alone Application that serves the purpose of helping users to find the status of Food trucks and the food they serve based on geography or filter out recipes that they can cook based on the course/cuisine/ingredients. The user will be able to save the recipes or their favorite food truck information, rate the same and comment on them if there are any suggestions and follow another user.
***

**Domain Objects**:
1. Recipes - The recipes that the user can view/save/rate
2. Food Truck - The Food Truck information that the user can view/save/rate
3. Rating - The number of starts that a Domain object can be given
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

