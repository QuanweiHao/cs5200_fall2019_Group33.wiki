Welcome to the cs5200_fall2019_Group33 wiki!

**Problem Statement**: In the Pokémon world, there are thousands of hundreds of Pokémons with different characters. The diversity makes Pokémon world super wonderful and amazing, but in the meantime, it is hugely different to manage those large data of Pokémon. Furthermore, interaction between players around the world happens thousands of times a second. In order to make it convenient for managers and users of Pokémon GO game to have a direct and clear interaction with the Pokémon world, a Pokémon database management system is needed.

**Proposed Solution:** 
To solve the problems mentioned above, we design this database to help anonymous users, players, developers, and administrators to do search, delete, create works on Pokémon Go by interacting with the database.

The database contains four potential domain objects which include: the teams, the gym, the shop, the RaidBattle, and the Pokémon.

 1. Pokémon includes Defender Pokémon(Pokémon defense in a gym), Boss Pokémon and Encounter Pokémon(Pokémon on the road and belongs to no one).  
 2. The gym belongs to a team.
 3. A gym contains 0-6 Pokémon with different owner (player).
 4. The shop contain items that can buy by using coins.
 5. Each RaidBattle contains a certain boss Pokémon. 


The players can: 
  1. search the Pokémon detail information by its name type or other information.
  2. choose their team in this system.
  3. put or remove their Pokémon from the Gym.
  4. buy items from the shop.
  5. See all of Pokémon belong to his or her.
  6. See the PokeDex (the index of all of Pokémon ).
  7. Add new Pokémon to player.
  8. Join a RaidBattle to fight the boss Pokémon.
  9. Search the Pokémon in a particular gym
  10. See items, drop or use the item
  

The developer can:
  1. create or delete new Pokémon to database.
  2. change the price of items in stop.
  3. add or remove item from stop.
  4. See the PokeDex (the index of all of Pokémon ).

The administrator can:
  1. search player or developer information by their user name.
  2. delete or create developer or player.
  3. management personal information of all users.

Our database also supports users to interact with each other:
  1. the administrator can create or delete players and developers. 
  2. the users can make friends with each other.
  3. the user can write feedback to the developer.
  4. the user can send a gift to other users.

![](https://github.com/QuanweiHao/cs5200_fall2019_Group33/blob/master/Pokemon.png)

**API EndPoint:**[https://pokeapi.co/](https://pokeapi.co/).

This website provides a RESTful API interface to highly detailed objects built from thousands of lines of data related to Pokémon. We specifically cover the video game franchise. Using this website, you can consume information on Pokémon, their moves, abilities, types, egg groups, and much more.

They currently have tens of thousands of individual items in our database, including:
* Moves
* Abilities
* Pokémon (including various forms)
* Types
* Egg Groups
* Game Versions
* Items
* Pokédexes
* Pokémon Evolution Chains

For Pokémon info, we use "pokemon/{id or name}/" endpoint to retrieve Pokémon by their name.  
