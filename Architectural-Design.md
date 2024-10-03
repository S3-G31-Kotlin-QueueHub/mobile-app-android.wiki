# Application Architecture

In our application architecture we decided to implement MVVM, Android strongly recommended this architecture and Composable (the tool used for build UI) needs that architecture for render the view. In the image you can see the general architecture for app, the model layer is managed by repository that allows to centralize the point of extract information and allows to have local storage and external services, and this information could be synchronized. 
![QueueHub-Componentes](https://github.com/user-attachments/assets/ae0cb8e8-3f89-433a-940b-149a9e52e3b1)
