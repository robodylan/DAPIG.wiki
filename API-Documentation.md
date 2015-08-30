## Connecting to a server
1. Connect to a server on port 74
2. The server will return your ID in the following format `ID:<key>`   
**example**   
`ID:5604049347`
3. This ID will be used for now on for modifying the player

## Setting username
1. Send the server a request in the following format `setUsername:<key>:<username>`  
**example**  
`setUsername:5604049347:player2`
2. This will set the player with that ID to the username specified

## Get player data
1. Send the server the request `getPlayers:`
2. The server will return  a formatted list of players in the following format  
`<username>,<x>,<y>,<(Forward | Left | Backward | Right)>, <health(0-100)%>\r\n`   
**example**  
`player1, 23, 43, Forward, 100`  
`player2, 16, 78, Backward, 50`  
`player3, 78, 23, Right, 25`

## Change player's directions
1. Send the server the request `setDirection:<key>:<(Forward | Left | Backward | Right)>`  
**example**  
`setDirection:5604049347:Forward`
2. This will set the direction the player is facing

## Move player
1. Send the server the request `isMoving:<key>:<(true | false)>`  
**example**  
`isMoving:5604049347:true`
2. This will cause your player to move or stop moving in the direction it is currently facing