
# Analysis of Overdrawing in Queuehub

In the video from [Queuehub](https://youtube.com/shorts/B9MQ7bup8iM), it can be seen how overdraw has been avoided on the login screen by removing colors from components that have the same color as the background. Overdraw signals (red color) only appear when the keyboard is opened. It is important to note that the search bar also shows overdraw, but this is unavoidable as it is a component that sits on top of others.

On the main screen, overdraw is seen in common class components and the welcome message, especially in images. This happens because the listed elements are a different color from the background, which makes it impossible to avoid overdraw. The same scenario happens on the Queues screen. Although the Recommended screen shows similar results, it can be seen that, apart from the listed elements, the rest of the components remain in blue-green colors (including the navigation bar).

On the profile screen, a similar case occurs because each component has a different color, which is important to help users distinguish sections of the screen.

Finally, the Detail screen shows almost no overdraw, with all components in blue-green colors, except for the image.

In conclusion, overdraw was avoided on most screens, appearing only in cases where it is necessary to keep sections distinct, such as in lists and icons.
