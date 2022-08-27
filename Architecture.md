# Threading and Channels

Every incoming user you upload to, gets its own thread.  
Every user you download from, gets its own thread.  
Channels are used to communicate with the threads.  

All of those threads send their states and logs to the App Aggregator thread.  
The App Aggregator has RwLocks and Mutexes shared with transmitic-core to store this data, which can be accessed by the UI.

![Transmitic-2022-08(13)](https://user-images.githubusercontent.com/4878195/187041788-19c2d28e-2c64-4b73-b95d-05d187c0f6e8.png)

