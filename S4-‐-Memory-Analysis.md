# Getting a Turn.
<img width="1365" alt="image" src="https://github.com/user-attachments/assets/d30e9c54-25e2-4941-93d9-12fe5baa077c">

From the analysis a noticeable use of Object[] and String can be seen, indicating that a significant number of instances of generic objects and strings have been allocated. This is an expected result due to the interactions and information exchange carried out by the application with the external service. Additionally, it is related to how memory is utilized to store the elements displayed in the UI.

Structures such as ArrayList and LinkedHashMap were also observed, which can be attributed to the mapping used for the list of elements. This is necessary for the application to handle scenarios involving offline functionality. Similarly, the memory consumption observed from instances of SnapshotIdSet is related to the use of Firebase for querying elements, which is expected given the requests made by the application.

On the other hand, memory consumption shows sudden peaks, which can be attributed to screen changes that require data loading, in this case from the Firebase backend. These spikes are typical during data fetching operations and when preparing data for display.

Overall, despite the temporary increase in memory usage, these instances were effectively managed, with a substantial portion allocated in the new space, indicating efficient garbage collection. However, there were isolated instances of memory leaks associated with certain classes that could potentially impact performance if not addressed.

# Profile review

<img width="1342" alt="image" src="https://github.com/user-attachments/assets/f19fc8ae-c44b-4f5d-a481-f0099710c4ef">
In the case where a user checks their profile, there is a noticeable increase in the objects stored in memory. Specifically, the rise in Object[] instances is evident, which aligns with their use in computations related to user statistics (e.g., the number of completed queues). Additionally, the presence of primitive structures like int[] and long[] is observed, indicating that these are being utilized for numerical calculations and data storage.

This behavior can be attributed to the need to process and display detailed information fetched from Firebase, such as the user’s past interactions and queue history. Moreover, the observed spike in SparseArray and LinkedHashMap$Entry instances suggests that these structures are being employed to manage and organize data dynamically for display in the profile screen.

The memory usage pattern aligns with expected operations when retrieving data from Firestore and processing it to populate the UI. 