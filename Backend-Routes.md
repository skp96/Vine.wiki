## Users Routes

|Request|Action|Route|Info|
|-------|------|-----|----|
|POST|CREATE|/api/users/|signup new user
|GET|SHOW|/api/users/:id|returns user information

## Session Routes

|Request|Action|Route|Info|
|-------|------|-----|----|
|POST|CREATE|/api/session/|creates a new login session for user
|DELETE|DESTROY|/api/session|logs user out of current session

## Wines Routes

|Request|Action|Route|Info|
|-------|------|-----|----|
|GET|SHOW|/api/wines/:id|returns a particular wine bottle's information
|GET|INDEX|/api/:users/:id/wines|returns all wine bottle's belonging to a user

## Reviews Routes
|Request|Action|Route|Info|
|-------|------|-----|----|
|GET|INDEX|/api/:users/:id/reviews|gets all reviews for a user
|POST|CREATE|/api/wines/:id/reviews|creates a new review
|GET|INDEX|/api/wines/:id/reviews/|returns all reviews for a particular bottle of wine
|PATCH|UPDATE|/api/wines/:id/reviews/:id|updates an exisiting review
|DELETE|DESTROY|/api/wines/:id/reviews/:id|deletes an existing review

## Comments Routes
|Request|Action|Route|Info|
|-------|------|-----|----|
|POST|CREATE|/api/reviews/:id/comments|creates a new comment for a review
|GET|INDEX|/api/reviews/:id/comments/|returns all comments for a particular review
|PATCH|UPDATE|/api/reviews/:id/comments/:id|update an existing comment
|DELETE|DESTROY|/api/reviews/:id/comments/:id|delete an existing comment

## Likes Routes
|Request|Action|Route|Info|
|-------|------|-----|----|
|POST|CREATE|/api/reviews/:id/likes|like a review
|PATCH|DESTROY|/api/reviews/:id/likes/:id|unlike a review
|GET|INDEX|/api/reviews/:id/likes|returns all likes for a particular review

## Shopping Cart Items Routes
|Request|Action|Route|Info|
|-------|------|-----|----|
|GET|INDEX|/api/shopping_cart_items/|returns all shopping cart items
|POST|CREATE|/api/shopping_cart_items/| adds a wine bottle to the shopping cart
|PATCH|UPDATE|/api/shopping_cart_items/:id/| update a shopping cart item
|DELETE|DESTROY|/api/shopping_cart_items/:id/| removes a shopping cart item
