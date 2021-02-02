**Welcome to the sew_me_capstone wiki!**

Sew me is an application that allows users to feel a part of the creation part of making their customized clothing. The customer can pick out a pattern that should have fabric, texture, and length recommendations based on the type of garment or the size of the garment the user requires. After selecting the clothing pattern, the user is then prompted to pick out the fabric that they would like each part of their garment to be sewn with. The user must use a fabric texture that aligns with what the pattern fabric recommendations. After making the selections, the user can add the clothes to the cart and purchase them.

Stretch Goal:
I would like a drag and drop feature where the user can interact with the application like playing with a paper doll where the user can put the clothes on an avatar and change the color to the fabric color that they picked out so they can visualize what the clothes may look like on them.

**Feature List:**
- Address
  1. A logged-in user should be able to update their address.
- Measurements
  1. A logged-in user should be able to update their measurements.
- Fabric
  1. All users should be able to view fabric.
  2. Any user should be able to purchase a pattern.
- Pattern
  1. All users should be able to view patterns.
  2. Any user should be able to purchase fabric.
- Tailor-Made
  1. A logged-in user should be able to purchase an item tailored by a sew-me seamstress.
- Cart
  1. Any user should be able to add an item to the cart.
  2. While in the shopping cart, a logged in user should have the ability to update the quantity of the product available.
  3. A logged in user should be able to delete an item in their shopping cart.
- Story
  1. After purchasing an item, a user will be prompted to create a story about the item that they purchased that will be featured on the Get Inspired Page.
  2. Both logged in users and logged out users should be able to read the reviews on the Get Inspired Page.
  3. The author of the story is the only person allowed to edit or delete the story.
- Search
  1. All users should be able to search the site.
  2. The search feature queries all product listing for the search requested.
  3. The user can update their search by typing in a new listing into the search bar and querying a new set of product lists.
  4. Clicking on a new link to another feature or doing a new search will change the queried view.

**Bonus Features**
-Likes
  1. A logged in user can like a story.

-Follows
  1. A logged in user can follow another logged in user.
 
**Database Schema**
   
   ![Database Schema](https://github.com/Scain3/sew_me_capstone/blob/main/sew_me_db_model.png)

**Planned Routes**

- Home ('/')
- Login ('/log-in')
- Profile Page('/profile-page')
- Register ('/register')
- Search ('/search')
- Single Pattern ('/pattern/:id')
- Single Fabric ('/fabric/:id')
- Tailor Page ('/tailor-me')
- Cart ('/cart')
- Add Inspiration ('/add-inspiration')
- Story ('/get-inspired')

** Technologies **
- Drag and Drop React Library
- Javascript
- Express
- Sequelize
- Pogresql
- React
- Redux

  


