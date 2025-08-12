user {
id: self.id,
username: self.username,
email:self.email
}

Recipe {
id: self.id,
title: self.title,
description: self.description,
ingredients: self.ingredients,  # Will return as Python list
instructions: self.instructions,
image_url: self.image_url,
user_id: self.user_id,
username: self.user.username
created: DT,
Updated:DT
}

Grocery_List {
id: self.id,
name: self.name,
user_id: self.user.id (FK),
username: self.user.username,
created: DT,
updated: DT
}

Favourites {
id: self.id,
user_id: self.user_id,
recipe_id: self.recipe_id, 
username: self.user.username,
recipe_title: self.recipe.title,
created: DT,
updated: DT
}

Comments {
id: self.id,
user_id: self.user_id,
recipe_id: self.recipe_id,
content: self.content,
username: self.user.username,
created: DT,
updated: DT
}

Likes {
d: self.id,
user_id:self.user_id,
recipe_id:self.recipe_id,
username: self.user.username
}