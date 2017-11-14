# Use a database
1. Have each robot saved into the database
2. On each heart beat;
    1. Stream each robot out
    2. Extract the _to send_ message and save it away
    3. Call the heartbeat function of each robot, saving their updated state
    4. Deliver all _to send_ messages to the recipients (maybe according to some randomised lossy function)
    5. Repeat

Downside is that this is very Kilobot focused and not generic for other hardware platforms.  
