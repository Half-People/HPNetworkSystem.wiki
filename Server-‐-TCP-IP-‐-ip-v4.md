# Server - TCP/IP - ip v4
- ## Example
```cpp
HPNS_REG_COMMAND(server_command,[&](nlohmann::json& data, HPNS::Internal::Base_NetworkObject* network_system,HPNS::ConnectDevice device){
    std::cout << "\n client [" << network_system->MSG_GetDeviceIP(device) << "] send message to server";
    network_system->MSG_SendMessageToClient(device,"client_command","this message from server");
})

int main(){
HPNS::Context::CreateContext();
HPNS::Server::TCP_IP4 server(3389);
server.Start();
}
```

- ## initialization
```cpp
TCP_IP4( HPort port, const char* ip = "127.0.0.1",int thread_count = -1);
```
- ## Setup Listen
```cpp
void Listen();
```


- ## For other functions, please refer to ([HPNS::Internal::Base_NetworkObject](https://github.com/Half-People/HPNetworkSystem/wiki/Network-system-basic-(HPNS::Internal::Base_NetworkObject)))