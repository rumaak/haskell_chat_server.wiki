Configuration files for the server have a very simple structure. Each line of a configuration file corresponds to the properties of a single room of a server. The format of the line is 

```
<name>:<password>:<number_messages>
```

where `<name>` si the name of the room, `<password>` is its password and `<number_messages>` specifies how many messages are remembered in the given room.
 
An example of a configuration file can be found in the `server_conf/` directory.