Welcome to the PI-1920v-LI51N-G14 wiki!
# API Documentation for COTA app.




|                  URI                 |                   Action                  |                    Filters                    |                  IDs                 |
|:------------------------------------:|:-----------------------------------------:|:---------------------------------------------:|:------------------------------------:|
| GET/groups/{gid}/tvshows | List of TV Shows in a group filtered by their average score | {min} < Average Score < {max} | {gid} = Group Id |
| /GET/tvshows/ | List of popular TV Shows |||
| /GET/tvshow | Search TV Show by name | {query}= TV Show's name  | |
| /GET/groups | Get All Groups | | |
| /GET/group/{gid} | Search Group by Id | | {gid} = Group Id |
| /PUT/groups/{gid} | Updates a Local Group | {name}= Group's name , {description}= Group's description | {gid} = group id  |
| /POST/groups/ | Creates a Local Group | {name}= Group's name , {description}= Group's description | |
| /POST/groups/{gid}/tvshow | Saves a TV Show to a Local Group | {query}= TV Show's name | {pid} = playlist id  |
| /DELETE/groups/{gid}/tvshow/{pid}/ | Deletes a TV Show from  a specific group | | {gid} = group id , {pid} = TV Show Id in a Local Group | 



