# Backend Routes

## HTML

`GET /` `StaticPagesController#root`

## API Endpoints

`### users `

`POST /api/users` - create new user
`GET /api/users` - retrieve information about user - wallet, game library

`### session `

`POST /api/session` - log in
`DELETE /api/session` - log out

`### games `

`GET /api/games ` - get list of all games
`GET /api/games/:id - get specific game, and its information

`### reviews `

`POST /api/games/:id/reviews` - create new game review
`GET /api/games/:id/reviews` - get all reviews for a certain game
`DELETE /api/games/:id/reviews/:id - delete a specific review for a game

`### users_owned_games `

`POST /api/games/:game_id/users_owned_games - user buys (owns) games


