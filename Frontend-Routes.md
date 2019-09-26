# **Frontend Routes**
Components are organized as follows:
* Root
  * App
  * NavBar
  * Main Components
  * Footer

The following routes, defined in App, will render components between NavBar and Footer

* /
    * Splash - introduction page 

* /wines/explore 
    * Search component - renders a list of search results

* /wines/:id
    * Wine component - renders a wine selection, including wine information
    * Reviews component - displays reviews for the selected wine
    * Comments component - displays comments made on all reviews of a selected wine
    * Likes component - display the number of likes for all reviews of a selected wine

* /profile
    * Profile component - displays the profile picture of the current user, includes wine bottles the user has reviewed, in addition to the reviews made

* /carts/:id
    * Cart component - displays all the wine bottles, including the selected quantity, item price, and total for each, the user is looking to purchase 