Welcome to the cs5200_fall2019_Group33 wiki!

**Problem Statement**: 

https://pokeapi.co/

**Proposed Solution:** 
To solve problems mentioned above, we design this database to help anonymous user,players, developers and administrators to do search, delete, create works on Pokémon Go by interacting with database.

The database contains four potential domain objects which includes: the teams, the gym , the shop, the RaidBattle and the Pokémon.

 1. Pokémon includes Defender Pokémon(Pokémon defense in a gym), Boss Pokémon and Encounter Pokémon(Pokémon on the road and belongs to no one).  
 2. The gym belongs to a team.
 3. A gym contains 0-6 Pokémon with different owner (player).
 4. The shop contain items which can buy by using coins.
 5. Each RaidBattle contains a certain boss Pokémon. 


The players can: 
  1. search the Pokémon detail information by its name type or other information.
  2. choose their team in this system.
  3. put or remove their Pokémon from the Gym.
  4. buy items from the shop.
  5. See all of Pokémon belong to his or her.
  6. See the PokeDEX (the index of all of Pokémon ).
  7. Add new Pokémon to player.
  8. Join a RaidBattle to fight the boss Pokémon.
  9. Search the Pokémon in a particular gym
  

The developer can:
  1. create or delete new Pokémon to database.
  2. change the price of items in stop.
  3. add or remove item from stop.
  4. See the PokeDEX (the index of all of Pokémon ).

The administrator can:
  1. search player or developer information by their user name .
  2. delete or create developer or player.
  3. management personal information of all of users.

Our database also support users to interact with each other:
  1. the administrator can create or delete players and developers. 
  2. the users can make friends with each other.
  3. the user can write feedback to developer.
  4. the user can send gift to other user.

The API we using is shown as below:

**API EndPoint:**[https://pokeapi.co/](https://pokeapi.co/)