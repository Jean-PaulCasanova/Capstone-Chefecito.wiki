Table_Recipes
id (Primary Key)
title (String, required)
description (Text)  
ingredients (JSON/text, required)
instructions (Text, required)
image_url (String)
user_id (Foreign Key to Users)
created_at (DateTime)
updated_at (DateTime)

Table_Grocery_List (parent table)
id (Primary Key)
name (String, required - e.g., "Weekly Shopping")
user_id (Foreign Key to Users)
created_at (DateTime)
updated_at (DateTime)

Table_Grocery_List (child table)
id (Primary Key)
grocery_list_id (Foreign Key)
item_name (String - could be recipe ingredient or custom item)
quantity (String, nullable)
notes (String, nullable)
checked_off (Boolean, default False)
created_at (DateTime)

Table_Favourites
id (Primary Key)
user_id (Foreign Key to Users)
recipe_id (Foreign Key to Recipes)
created_at (DateTime)

Table_Comments
id (Primary Key)
user_id (Foreign Key to Users)
recipe_id (Foreign Key to Recipes)
content (Text, required)
created_at (DateTime)
updated_at (DateTime)

Table_Likes
id (Primary Key)
user_id (Foreign Key to Users)
recipe_id (Foreign Key to Recipes)
created_at (DateTime)



