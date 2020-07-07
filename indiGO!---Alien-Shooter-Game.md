This a simple 2D shooter game:

### IndiGO!

-------------------------------------------------
**Are you a gamer?**

Check out the User Manual from here >>> [USER_MANUAL.md][https://github.com/ilkyazar/alien-shooter-game/blob/master/USER_MANUAL.md]

--------------------------------------------------
There is registration and authentication functionality. Players can create accounts
using a unique username and sign in with their account information to access the game.

The game includes leaderboards. Players are listed by their scores in the game. Leaderboards for the most recent week (last 7 days) and the most recent month (last 30 days) are accessible. 

The game server implementation is under the [server](https://github.com/ilkyazar/alien-shooter-game/tree/master/server) folder. Also, a database is designed according to the requirements which is communicating with the game server. Database schema can be seen in [DB_schema.pdf](https://github.com/ilkyazar/alien-shooter-game/blob/master/server/DB_schema.pdf) and also in [DB_schema.png](https://github.com/ilkyazar/alien-shooter-game/blob/master/server/DB_schema.png).

The client implementation is under the [client](https://github.com/ilkyazar/alien-shooter-game/tree/master/client) folder.

For the multiplayer level, a multiplayer-server is implemented. It can be seen under the [multiplayer-server](https://github.com/ilkyazar/alien-shooter-game/tree/master/multiplayer-server) folder. Multiplayer server handles sessions of two clients (players).

Unit tests are provided under [PlayerTest](https://github.com/ilkyazar/alien-shooter-game/tree/master/server/src/test/java/com/example/playerTest) for Player and [LeaderboardTest](https://github.com/ilkyazar/alien-shooter-game/tree/master/server/src/test/java/com/example/leaderboardTest) for Leaderboard. 

Postman collection is provided under [group1.postman_collection.json](https://github.com/ilkyazar/alien-shooter-game/tree/master/server/group1.postman_collection.json).

Swagger documentation can be seen in:

http://localhost:8080/swagger-ui.html#/

JSON Response:

http://localhost:8080/v2/api-docs



For building the executables, please run: `bash build.sh` in the main directory.

The executable files for [server](https://github.com/ilkyazar/alien-shooter-game/blob/master/executables/server_group1.war), [client](https://github.com/ilkyazar/alien-shooter-game/blob/master/executables/client_group1.jar) and [multiplayer-server](https://github.com/ilkyazar/alien-shooter-game/blob/master/executables/multiplayerserver_group1.jar) will be created and placed under "executables" folder with names servergroup1.war, clientgroup1.jar and multiplayerservergroup1.jar respectively.


In order to play:
* First execute servergroup1.war that connects to the database and handles the web services API.
* Secondly, execute multiplayerservergroup1.jar that handles the communication between two players for multiplayer level. This server opens a new session for each pair of players.
* Finally run clientgroup1.jar to start the game. 


All in all, it will be:

bash build.sh

cd executables

java -jar server_group1.war

java -jar multiplayerserver_group1.jar

java -jar client_group1.jar



**Player**

Sign Up

URL: /api/player/signup
Method: POST

Sample request body:
{
    "playerId": 10,
    "username": "test",
    "password": "test"
}

Sample response body:
{
    "playerId": 10,
    "username": "test",
    "password": "dGVzdA=="
}

Login Player

URL: /api/player/login
Method: POST

Sample request body:
{
    "playerId": 10,
    "username": "test-newname",
    "password": "test"
}


Sample response body:
true



Get All Players

URL: /api/player/getAllPlayers
Method: GET

Sample response body:
[
    {
        "playerId": 8,
        "username": "ilkyazar",
        "password": "cGFzc3dvcmQx"
    },
    {
        "playerId": 9,
        "username": "dilsada",
        "password": "cGFzc3dvcmQy"
    },
    {
        "playerId": 10,
        "username": "testo",
        "password": "dGVzdA=="
    }
]

Update Player

URL: /api/player/update
Method: POST

Sample request body:
{
    "playerId": 10,
    "username": "test-newname",
    "password": "test"
}

Sample response body:
{
    "playerId": 10,
    "username": "test-newname",
    "password": "dGVzdA=="
}

Find Player by username

URL: /api/player/find/{username}
Method: POST

Sample response body:
{
    "playerId": 8,
    "username": "ilkyazar",
    "password": "cGFzc3dvcmQx"
}

Delete Player

URL: /api/player/delete/{userId}
Method: DELETE

Sample response body:
{
    "playerId": 10,
    "username": "test-player2-newname",
    "password": "playertest2"
}



**Leaderboard**

Get All Leaderboards

URL: /api/leaderboard/getAllLeaderboards
Method: GET

Sample response body:
[
    {
        "leaderboardId": 2,
        "playerId": 8,
        "score": 100,
        "date": "2048-05-08 12:12:12.0"
    },
    {
        "leaderboardId": 3,
        "playerId": 9,
        "score": 100,
        "date": "2020-03-19 12:12:12.0"
    },
    {
        "leaderboardId": 6,
        "playerId": 8,
        "score": 100,
        "date": "2020-03-24 14:48:12.0"
    },
    {
        "leaderboardId": 7,
        "playerId": 8,
        "score": 100,
        "date": "2000-03-21 16:48:12.0"
    },
    {
        "leaderboardId": 8,
        "playerId": 8,
        "score": 100,
        "date": "1999-03-21 16:48:12.0"
    },
    {
        "leaderboardId": 4,
        "playerId": 9,
        "score": 1005,
        "date": "2048-05-08 12:12:12.0"
    },
    {
        "leaderboardId": 5,
        "playerId": 9,
        "score": 1005,
        "date": "2048-05-08 12:12:12.0"
    }
]

Add Leaderboard Entry

URL: /api/leaderboard/addLeaderboardEntry
Method: POST

Sample request body:
{
        "score": 100,
        "date": "2000-03-21 16:48:12.0",
        "playerId": 8,
        "leaderboardId": 7
    }

Sample response body:
{
    "leaderboardId": 7,
    "playerId": 8,
    "score": 100,
    "date": "2000-03-21 16:48:12.0"
}

Get Weekly Leaderboard

URL: /api/leaderboard/leaderboardweekly
Method: GET

Sample response body:
[
    {
        "leaderboardId": 6,
        "playerId": 8,
        "score": 100,
        "date": "2020-03-24 14:48:12.0"
    }
]

Get Monthly Leaderboard

URL: /api/leaderboard/leaderboardmonthly
Method: GET

Sample response body:
[
    {
        "leaderboardId": 3,
        "playerId": 9,
        "score": 100,
        "date": "2020-03-19 12:12:12.0"
    },
    {
        "leaderboardId": 6,
        "playerId": 8,
        "score": 100,
        "date": "2020-03-24 14:48:12.0"
    }
]


