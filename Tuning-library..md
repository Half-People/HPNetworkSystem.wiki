# Macro event
- ### You can open the `HPNS.h` file to find it and you can modify it

#### 1. Enable server functionality
```cpp
#define HPNS_SERVER_ACTIVATE true // Defaults to true
```
#### 2. Enable client functionality
```cpp
#define HPNS_CLIENT_ACTIVATE true // Defaults to true
```
#### 3. Enable log functionality
```cpp
#define HPNS_LOG_ACTIVATE true // Defaults to true
```
#### 3. Adjust the maximum size of received or sent packets.
```cpp
#define HPNS_RECV_BUFFER_SIZE 4096// Defaults to 4096
```