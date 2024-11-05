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

  - **ID:** 4
  
  - **Event description:** 

  - **System response:**

  - **Possible Anti-patterns:** 

  - **Caching and retrieving strategy:** Network Only.

  - **Storage type:** 

  - **Stored data type:** 


## Scenario 5: Offline active turn

  - **ID:** 5
  
  - **Event description:** It is the turn of the user, but it lost the connection

  - **System response:** Notify and inform the user through a message about the connectivity problem and caching the last information about the turn state

  - **Possible Anti-patterns:** #3 Non-Informative Message, #1 Blocked Application 

  - **Caching and retrieving strategy:** Network falling back to cache

  - **Storage type:** Cache manager

  - **Stored data type:** Turn state. In our application the turn can have a fourth state: cancelled, waiting, active and ended. In this case the state single value about the active state turn.



## Scenario 6: 

  - **ID:** 6
  
  - **Event description:** 

  - **System response:**

  - **Possible Anti-patterns:** 

  - **Caching and retrieving strategy:** Network Only.

  - **Storage type:** 

  - **Stored data type:** 

