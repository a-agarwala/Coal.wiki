```javascript
{
    entities: {
        users: {
             1: {
                id: 1,
                username: 'gamepro66',
                wallet: 4350,       
          }
        },
        games: {
             1: {
                id: 1
                title: 'Half-Life 2'
                price: 1999,
                metascore: 96,
                developer: 'Valve',
                requirements: (text),
                sideDesc: (text),   
                mainDesc: (text),
             }
        },
        reviews: {
              1: {
                id: 1
                recommended: true,
                authorId: 1,
                gameId: 1,
                developer: 'Valve',
                body: (text),
                createdAt: '12/3/07 5:58pm',
             }
        },   
        usersOwnedGames: {
               1: {
                ownerId: 1,
                gameId: 1,
                purchaseDate: '12/1/07 12:13pm',
               }
        },
    },

    session: {
              {
               currentUserId: 1,
               shoppingCart: {
                        { 
                         gameIdsInCart: [2, 3, 7]
                        }
               }
               }
    },

    errors: {
              {
               sessionErrors: ['invalid password'],
               shoppingErrors: ['insufficient funds'],
               }
    }
  
}
```