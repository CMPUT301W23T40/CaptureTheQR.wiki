# Product Backlog:
All product backlog can be found [here](https://github.com/orgs/CMPUT301W23T40/projects/1) in form of a project board. 


# User Interface Mockups and Storyboard Sequences
<img width="726" alt="Screen Shot 2023-02-12 at 6 31 49 PM" src="https://user-images.githubusercontent.com/70451233/218351264-165c83af-624a-4fa8-8aa0-86f9d57818c8.png">



<img width="983" alt="Screen Shot 2023-02-12 at 6 38 01 PM" src="https://user-images.githubusercontent.com/70451233/218351830-80b68e4d-ea0f-4c46-8894-a60d03bee91a.png">


<img width="599" alt="Screen Shot 2023-02-12 at 6 39 10 PM" src="https://user-images.githubusercontent.com/70451233/218351932-b9cfdc7d-0317-484e-8bfd-e901a02be025.png">



# Object-Oriented Analysis
To complete our OO Analysis, we have implemented CRC cards to easily identify the responsibilities and collaborators of each class


## Player
###
| Responsibilities | Collaborators|
| --- | --- |
| Can view QR Codes (all or their own) |QR Code, QR Code Library |
| Can remove their QR Codes| QR Code, QR Code Library |
| Can search for nearby QR codes | QR Code, Map |
| Can search for other players |Scoreboard|
| Can view other players' profile |Scoreboard|
| Can comment on QR codes | QR Code, Scoreboard |
| Scan/add the QR code | QR Code, QR Analyzer|
| Can record geolocation of QR code object/location | Map, QR Code |
| Can take and share photo of QR code object/location | Photo, QR Code |
| Has a unique username and contact information |---|
| Records the user's unique device |---|
| Calculate sum of scores from their QR Codes and other metrics | QR Code |
| Has list of their own scanned QR Codes | QR Code |
| Show estimate of their rank for the highest scoring unique QR code | Scoreboard |

## PlayerInfo
###
| Responsibilities | Collaborators|
| --- | --- |
|Records the player| Player|
|Records the geolocation where this particular player scanned the code| Map|
|Records the Player's comments|Player,Comment|

## QR Analyzer 
### 
| Responsibilities | Collaborators|
| --- | --- |
| Get information from the scanned QR code | |
| Convert QR code content to hash value |QR Code|
| This class will assign a human readable name to the QR code scanned| QR code |
| This class will create a visualization for the QR | QR code |
| Calculate score of the QR code |QR Code|
| Create QR code object to store its info | QR Code |


## Map
### 
| Responsibilities | Collaborators|
| --- | --- |
| Get the geolocation of the player | Player |
| Show the nearby QR Codes on map | QR Code |
| Has list of all scanned QR Codes | QR Code |
| Search for QR Codes by the geolocation | QR Code |
| Display list of QR Codes near the searched geolocation | QR Code |



## QR Code
### 
| Responsibilities | Collaborators|
| --- | --- |
| Save the hash value representation of the QR Code | QR Analyzer |
| Save the name of the QR |QR Analyzer |
| Has list of players that scanned this | Player, PlayerInfo |
| Has list of geolocations | Player, Map, PlayerInfo |
| Save the visualization | QR Analyzer |
| Save the QR score | QR Analyzer, Scoreboard |
| Has list of comments associated with the QR Code | Comment |


## QR Code Library
### 
| Responsibilities | Collaborators|
| --- | --- |
| Allow player to choose to browse all scanned QR codes or all their own | QR Code |
| Display list of desired QR Codes | QR Code |
| Can view detailed QR Code info | QR Code, Player, Comment|


## Scoreboard
### 
| Responsibilities | Collaborators|
| --- | --- |
| Allow player to choose ranking metric (highest scoring QR codes, the most QR codes, the highest sum of QR codes, or highest scoring QR codes in a region) | Player, QR Code, Map |
| Display list of players based on rank | Player |
| Has list of all players | Player |
| Show the approximate ranking of the user | Player |
| Allow player to search for other players by username | Player |


## Comment
### 
| Responsibilities | Collaborators|
| --- | --- |
| Maintains name of player and its content | Player, QR Code |
| React to the comments | Player, QR Code |


