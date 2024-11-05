Our eventual connectivity strategies ensure a good user experience, even in offline scenarios: 

- In authentication, if you don´t have internet connection you won´t use the application. But the application shows the error message and also save the information which the user has to authenticate in the text fields. 

- In recommended places, if you don´t have internet connection the last recommended places manage by the user will be shown, because the application will save this information in local storage. 

- In the profile screen, if you lost connectivity, the local storaged data will be used to show the user data, this happens because the data is stored when the user Logs In in the Local Storage via Preferences.

- In the Detailed Screen, the information about places is shown in offline situations. The data was stored when there was connectivity in the Local storage, so it can be accessed for watching places's information.

- When an user is in a queue, the app saves the turn state and send a notification that shows the user that the app lost connection. THe state will be uploaded when connectivity is back.

- In the feature of waiting for a turn in a queue, the app saves the actual position of the user in the queue and notify the user that the connection was lost and aking them to reconnect or to go to the stablisment for reviewing its turn.