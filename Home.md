Welcome to the PI-1920v-LI51N-G14 wiki!
# API Documentation for COTA app.




|                  URI                 |                   Action                  |                    Filters                    |                  IDs                 |
|:------------------------------------:|:-----------------------------------------:|:---------------------------------------------:|:------------------------------------:|
| GET/games/                           |        List game using the name           |                                               |                                      |
| /GET/game/                           |          List game using the name         |                  name={name}                  |                                      |
| /POST/groups/                        |          Creates a Local group            |     name={name} description={description}     |                                      |
| /PUT/groups/{gid}/                   |           Updates Local plalist           |     name={name} description={description}     |                                      |
| /GET/groups/                         |           List all saved groups           |                                               |                                      |
| /GET/groups/{gid}                    | List a playlist using  the playlist's id  |                                               |          {pid} = playlist id         |
| /POST/groups/(.*)/game/              |  Saves a game to a  specific group        |                   name={name}                 |          {pid} = playlist id         |
| /DELETE/groups/(.*)/game/(.*)/       |   Deletes a game from  a specific group   |         artist={artist} track={track}         | {pid} = group id {pid} = game id     |




