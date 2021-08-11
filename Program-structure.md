The main entry point of the program is the `main` function in the `app/Main.hs` file. However, most of the source code is in the `Server` module. We are going to take a closer look at this module.

## The `Server` module
The `Server` module provides the `serve` function, which contains the whole server loop. It also contains many other functions, which the `serve` function makes use of - the description of the most important ones is given below. Several new types are also introduced, whose description is given below as well.

### Important functions
#### `serve`
```
serve
|- parseConfig
|- roomPrompt
|- namePrompt
\  handleClient
```

This function initializes the server and then handles incoming TCP connections. During the initialization, the rooms of the server are created according to either default or user-specified configuration file; the `parsedConfig` function is responsible for that. Then the server starts listening for incoming TCP connections. Upon connecting, a user is asked to provide the name of the room he wishes to join, its password, and his own username; these are handled by the `roomPrompt` and `namePrompt` functions. If these all succeed, the user will receive messages sent to the corresponding room and can also write his own messages to the room. The `handleClient` function takes care of that. 

#### `parseConfig`, `createRoom`
```
parseConfig
\  createRoom
```

The `parseConfig` function creates room using `createRoom` for every well-formed line of the configuration file. Creating new room consists of creating a new `Room` object with parameters corresponding to the parameters specified in the configuration file.

#### `roomPrompt`, `passwordPrompt`, `namePrompt`
```
roomPrompt
\  passwordPrompt
```

Every prompt requests some information from the user. `roomPrompt` asks the user for the name of the room he wishes to join; if the transaction is successful, the `passwordPrompt` is used to request the password corresponding to the given room.

The `namePrompt` function works analogously.

#### `handleClient`
```
handleClient
|- deliverMessages
\  storeMessages
```

The `handleClient` function takes care of both sending and receiving messages from a user. To handle sending messages from server to the user, the `deliverMessages` function is used; to handle incoming messages, the `storeMessages` function is used.

#### `deliverMessages`, `sendPrevious`
```
deliverMessages
\  sendPrevious
```

There are two main responsibilities `deliverMessages` takes care of: sending last `n` messages sent to the corresponding room to the user and sending messages that are currently being sent to the said room. The latter is trivial, the former is handled by `sendPrevious`.

The `sendPrevious` function locks the mutex of the room the user is joining. Then it resolves a sequence of indices into the cyclical buffer of messages, such that the indices describe the chronological order of messages in the buffer. Messages in the buffer corresponding to these indices are then sent to the user. After the messages are sent the lock is released.

#### `storeMessages`, `messageUser`, `insertPrevious`
```
storeMessages
\  messageUser
   \  insertPrevious
```

The `storeMessages` function reads a message from the user and passes it to `messageUser`. The `messageUser` function execution consists of two steps - first, the message is broadcasted to the corresponding room, and second, the message is stored in the history of the room. The latter is done by the `insertPrevious` function.

`insertPrevious` acquires a lock on the room, writes the new message to its history, and then releases the lock.

### Types
#### Room
Object representing a server room. Fields `name`, `password` and `memorySize` are self-explanatory; the `broadcast` field contains a broadcast (write-only) `TChan` variable used to distribute new messages between users connected to a given room; the `messages` field is used to store last `n` messages sent to the room.

#### MessageHistory
The `MessageHistory` object represents a buffer storing last `n` messages sent to the corresponding room. The messages themselves are stored in the `buffer` field; however, we still need to know how many messages are stored in the buffer and what is the index of the first message (that is, the oldest one). For that, the `count` and `pointer` fields are used. Because the process of reading / updating a buffer is multi-step, we need a mutex to ensure there aren't two threads accessing the buffer at once.







