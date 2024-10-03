# App Architectural Styles

The application architectural style that we decided to our application was Client-Server, this is mandatory because we have many devices in which the different stakeholders can access to the information that are centralized in the backend services. 
![QueueHub-Page-7](https://github.com/user-attachments/assets/df2e081e-d13e-46da-9f08-5338853a8847)
 
# App Architectural Pattern

In our application architecture pattern, we decided to implement MVVM, Android strongly recommended this architecture and Composable (the tool used for build UI) needs that architecture for render the view. In the image you can see the general architecture for app, the model layer is managed by repository that allows to centralize the point of extract information and allows to have local storage and external services, and this information could be synchronized. 
![QueueHub-Componentes](https://github.com/user-attachments/assets/ae0cb8e8-3f89-433a-940b-149a9e52e3b1)

# Component Diagram and Deployment Infrastructure

There is the components diagram and deploy architecture of our application, each connection has a HTTP protocol. In this sprint we don't have the possibility to deploy that in a computer service but could be better if the communication between app and backend could be in a HTTPS response, and the Analytic and Backend could instantiate in a private network but also in different servers.

![QueueHub-Page-8](https://github.com/user-attachments/assets/40ed4d22-612a-4fcf-8108-eafd18e9bae5)


