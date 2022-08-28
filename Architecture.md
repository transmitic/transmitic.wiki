# Threading and Channels

Every incoming user you upload to, gets its own thread.  
Every user you download from, gets its own thread.  
Channels are used to communicate with the threads.  

All of those threads send their states and logs to the App Aggregator thread.  
The App Aggregator has RwLocks and Mutexes shared with transmitic-core to store this data, which can be accessed by the UI.


![Transmitic-2022-08(13)(2)(2)(4)](https://user-images.githubusercontent.com/4878195/187087450-512a0fa1-f374-4402-9c35-6f30d8df2a07.png)

