
# Analysis of Overdrawing in Queuehub
To start in [this video](https://youtube.com/shorts/fM-ZywXpx4A?feature=share) you can see the state of overdrawing before micro-optimization the application, in the sign in screen and in detailed screen you can see the areas where the UI has more overdrawing. Here we found an opportunity to do an optimization.

In the video from [Queuehub](https://youtube.com/shorts/B9MQ7bup8iM), it can be seen how overdraw has been avoided on the login screen by removing colors from components that have the same color as the background. Overdraw signals (red color) only appear when the keyboard is opened. It is important to note that the search bar also shows overdraw, but this is unavoidable as it is a component that sits on top of others.

The main changes make to sign up screen can be seen in the following image, lines 276 and 277 define the background of the text field.

![image](https://github.com/user-attachments/assets/81169985-2b6d-4a5f-94f0-e6337f3d9e41)

As you can see, the card was removed, and the TextField´s background color was changed to transparent. This is the old code: 

![image](https://github.com/user-attachments/assets/28f80b27-ccb6-48d2-be73-b13b50cd406a)

The same process was made in others text field.

In the sign up screen, cards were removed and background were changed to transparent

![image](https://github.com/user-attachments/assets/ad11dd38-e373-4469-9d72-13dc602592c8)


This is the old code:

![image](https://github.com/user-attachments/assets/e59f24e7-30bc-4aa7-9ed1-9cd5ff03b069)



On the main screen, overdraw is seen in common class components and the welcome message, especially in images. This happens because the listed elements are a different color from the background, which makes it impossible to avoid overdraw. The same scenario happens on the Queues screen. Although the Recommended screen shows similar results, it can be seen that, apart from the listed elements, the rest of the components remain in blue-green colors (including the navigation bar).

On the profile screen, a similar case occurs because each component has a different color, which is important to help users distinguish sections of the screen.

Finally, the Detail screen shows almost no overdraw, with all components in blue-green colors, except for the image.

In conclusion, overdraw was avoided on most screens, appearing only in cases where it is necessary to keep sections distinct, such as in lists and icons.
