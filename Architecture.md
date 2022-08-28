# Threading and Channels

Every incoming user you upload to, gets its own thread.  
Every user you download from, gets its own thread.  
Channels are used to communicate with the threads.  

All of those threads send their states and logs to the App Aggregator thread.  
The App Aggregator has RwLocks and Mutexes shared with transmitic-core to store this data, which can be accessed by the UI.


![Transmitic-2022-08(13)(2)(2)(1)](https://user-images.githubusercontent.com/4878195/187059946-6261f36e-fd0f-4e8f-bc8e-43335f717a40.png)

