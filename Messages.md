# Message format
Each message are on the following form
```
recipient;sender;message_type;action;time_stamp;arg_1;arg_2;...arg_n;
```
A message can have no arguments.

`recipient`,`sender`, and the arguments are encoded in Base64.

## recipient
The name of the recipient of the message (normally just the username or `server`)
##sender        
The name of the sender of the message (normally just the username or `server`)
##message_type  
The type of the message. **More info coming soon**
## action        
What kind of action does the message perform. **May be `null` More info coming soon**
##time_stamp    
A UTC time-stamp in milliseconds.
##arguments     
A `;` separated list of arguments. **More info coming soon**

