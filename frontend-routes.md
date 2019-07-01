##Frontend Routes

Component organization:

* `Root`
  * `App`
    * `Navigation`
     * `main component`
    * `Footer`

These will be the main components:

* `/`
  * `GameIndex`
* `/newuser`
  * `NewUser&Login`
* `/login`
  * `NewUser&Login`
* `/game/:gameId`
  * `GamePurchase`
    * `GameReviews`
      * `NewReviewForm`
* `/users/:userID`
  * `GameLibrary`
