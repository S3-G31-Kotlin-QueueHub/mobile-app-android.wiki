In caching strategies, we implemented these strategies: 

- To start, we use Glide to avoid unnecessary request to download an existing image from internet. That helps the application to have more performance, and avoids using a lot of resources in unnecessary tasks. As you can see in the following images we implemented Glide in this composable to render a Glide Image. 
![image](https://github.com/user-attachments/assets/61678859-d07a-4792-bcf3-762d77219914)
![image](https://github.com/user-attachments/assets/82c6b866-7cf5-46b0-adc0-3c94003f8cf2)

- Then, is important to have a quick way to get data after downloading that data from internet, by make that we implemented cache structures as ArrayMap, we take into account the initial capacity of that structure to avoid waste of space in main memory. With that we only once for session download the information of all places from internet.
![image](https://github.com/user-attachments/assets/04e87e6d-406a-4c5c-8fd3-fd80d1a78e4d)

- And the last caching strategy is implemented by default in Firebase, one tool that we are using, this tool is explained in more detail in local strategies. 
