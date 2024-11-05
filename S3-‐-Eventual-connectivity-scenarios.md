# Eventual Connectivity Scenarios
## Scenario 1: 

  - **ID:** 1
  
  - **Event description:** 

  - **System response:**

  - **Possible Anti-patterns:** 

  - **Caching and retrieving strategy:** Network Only.

  - **Storage type:** 

  - **Stored data type:** 


## Scenario 2: Offline waiting turn
* **ID:** 2

* **Event description:** The user is waiting their turn, but the connection is lost

* **System response:** Store the last information about the user turn and show a message indicating the connectivity problem and ask the user to arrive at the place or recover the connection.

* **Possible Anti-patterns:** #3 Non-Informative Message, #1 Blocked Application 

* **Caching and retrieving strategy:** Network falling back to cache

* **Storage type:** Cache manager

* **Stored data type:** Information related to the turn like single value turn number and single value current turn number of the queue.



## Scenario 3: 

  - **ID:** 3
  
  - **Event description:** 

  - **System response:**

  - **Possible Anti-patterns:** 

  - **Caching and retrieving strategy:** Network Only.

  - **Storage type:** 

  - **Stored data type:** 


## Scenario 4: 

  - *ID:* 4
  
  - *Event description:*  The user is about to join into a queue of a restaurant. It processes the petition retreiving the place data to send a request to the server, but the connection was lost and it could not be sended.

  - *System response:* The application blocks the botton and shows a message explaining that the connection was lost.

  - *Possible Anti-patterns:* #3 Non-Informative Message. #7 Unavailable functionality after connection recovery.

  - *Caching and retrieving strategy:* Network Only.

  - *Storage type:* Local Storage

  - *Stored data type:* The loaded places by the user is a List of ObjectPlaces that contains information about the place, such as id, name, and address. In this way, when the connectivity is back, the application could send the request after connvection recovery.





## Scenario 5: Offline active turn

  - **ID:** 5
  
  - **Event description:** It is the turn of the user, but it lost the connection

  - **System response:** Notify and inform the user through a message about the connectivity problem and caching the last information about the turn state

  - **Possible Anti-patterns:** #3 Non-Informative Message, #1 Blocked Application 

  - **Caching and retrieving strategy:** Network falling back to cache

  - **Storage type:** Cache manager

  - **Stored data type:** Turn state. In our application the turn can have a fourth state: cancelled, waiting, active and ended. In this case the state single value about the active state turn.



## Scenario 6: 

  - *ID:* 6
  
  - *Event description:* The user is about to see his app profile with his stats. When he enters the screen, the connection was lost and the app can't retrieve data about the user.

  - *System response:* Cancel the retrive operation and get the information stored in the local storage.

  - *Possible Anti-patterns:*  #3 Blocked Application #4 Lost Content

  - *Caching and retrieving strategy:* Network falling back to cache

  - *Storage type:* Local Storage

  - *Stored data type:* The app saves information about the user in preferences, and the information in local storage about the common places of an user.