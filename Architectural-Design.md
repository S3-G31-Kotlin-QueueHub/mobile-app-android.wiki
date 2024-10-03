# Application Architecture

In our application architecture we decided to implement MVVM, Android strongly recommended this architecture and Composable (the tool used for build UI) needs that architecture for render the view. In the image you can see the general architecture for app, the model layer is managed by repository that allows to centralize the point of extract information and allows to have local storage and external services, and this information could be synchronized. 
![image](https://github.com/user-attachments/assets/a45ed683-e1c8-41a5-97f6-1134050b9697)
