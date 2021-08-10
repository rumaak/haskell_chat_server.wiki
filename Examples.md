Example usage of the application.

### Basic example
First, start up the server by typing `cabal run`. Connect to the server
from two different ports by starting two `telnet` sessions.

![Basic connect](https://github.com/rumaak/haskell_chat_server/blob/d4aafb6da8966ed2440034a047b51fd58236082d/docs/images/basic_connect.png)

Because we didn't specify any custom config file when running the
application, a default config file is used - `server_conf/rooms_default.conf`.
According to the default config file the server runs offers two rooms,
namely `room1` and `room2` with corresponding passwords. We are going to join
`room1` from both `telnet` sessions.

![Basic credentials](https://github.com/rumaak/haskell_chat_server/blob/d4aafb6da8966ed2440034a047b51fd58236082d/docs/images/basic_credentials.png)

Now we can type some messages from either session and see that they are
also sent to the other currently joined user. We can end either session
by hitting `ctrl+c`.

![Basic messages](https://github.com/rumaak/haskell_chat_server/blob/d4aafb6da8966ed2440034a047b51fd58236082d/docs/images/basic_messages.png)

### Room exclusivity
Similar to the previous case, we start up the server and join it from two
different `telnet` sessions. But this time, we are going to join different
rooms.

![Exclusive connect](https://github.com/rumaak/haskell_chat_server/blob/d4aafb6da8966ed2440034a047b51fd58236082d/docs/images/exclusive_connect.png)

We can type several messages in either session to see that the messages can
indeed be read only in the room the user has joined.

![Exclusive messages](https://github.com/rumaak/haskell_chat_server/blob/d4aafb6da8966ed2440034a047b51fd58236082d/docs/images/exclusive_messages.png)

### Message memory
Aside from room name and password there is a third parameter for each room
in the default configuration file. This number corresponds to the number of
messages the server remembers - these are sent to anyone who just
connected to the given room.

We start up the server, connect from single `telnet` session to the first
room and issue at least five messages.

![Memory send](https://github.com/rumaak/haskell_chat_server/blob/d4aafb6da8966ed2440034a047b51fd58236082d/docs/images/memory_send.png)

After connecting to the same room from a different `telnet` session we can
see last 5 messages that were sent to the given room.

![Memory receive](https://github.com/rumaak/haskell_chat_server/blob/d4aafb6da8966ed2440034a047b51fd58236082d/docs/images/memory_receive.png)

The same behavior can be replicated with the second room, there, however,
10 last messages are stored.

### Custom config
A user might wish to specify his own rooms. The easiest way to do that is
to create another config file in the `server_conf/` directory, say
`server_conf/custom.conf`. This new file might look for example like this:

```
myroom:mypasswd:3
```

To use the custom config, it is necessary to specify it when starting the
server, i.e. instead of running `cabal run` we run

```
cabal run haskell-chat-server "server_conf/custom.conf"
```

Upon connecting to the server we can see the room we specified and check
that it works as intended.

![Custom config](https://github.com/rumaak/haskell_chat_server/blob/d4aafb6da8966ed2440034a047b51fd58236082d/docs/images/custom_conf.png)

