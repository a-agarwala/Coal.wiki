# Backend Routes

## HTML

`GET /` `StaticPagesController#root`

## API Endpoints

`### users `

`POST /api/users` - create new user
`GET /api/users/:id` - retrieve information about user - wallet, game library

`### session `

`POST /api/session` - log in
`DELETE /api/session` - log out

`### games `

`GET /api/games ` - get list of all games
`GET /api/games/:id - get information on specific game

`### reviews `

`POST /api/games/:id/reviews` - create new game review
`GET /api/games/:id/reviews` - get all reviews for a certain game

  `DELETE /api/games/:id/reviews/:id` - delete a specific review for a game
    OR?
  `DELETE /api/users/:id/reviews/:id` - user deletes one of their own reviews

`PATCH /api/games/:id/reviews/:id` - user updates a specific review for a game

`### shopping_carts `

`POST /api/shopping_carts` - create new shopping cart, get user_id from current user, set id of cart to === user_id

`DELETE /api/shopping_carts` - delete shopping cart, get id of cart from current user

`### cart_games `

`POST /api/cart_games` - add game to shopping cart, get shopping cart id from current user's id
`DELETE /api/cart_games/:id` - remove game from shopping cart, :id is id of specific cart_game

`### users_owned_games `

`POST /api/users_owned_games` - record game ownership info, owner_id will come from current user's id
