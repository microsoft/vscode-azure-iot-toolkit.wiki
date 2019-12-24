## How to read device-to-cloud messages from the built-in and custom endpoints?

* Reading from [Built-in-endpoint](https://github.com/Microsoft/vscode-azure-iot-toolkit/wiki/Monitor-IoT-Hub-D2C-Message)

* Reading from [Azure Storage containers](https://azure.microsoft.com/en-us/features/storage-explorer/)

* Reading from [Event Hubs](https://docs.microsoft.com/en-us/azure/event-hubs/event-hubs-dotnet-standard-getstarted-receive-eph)

* Reading from [Service Bus Queues](https://docs.microsoft.com/en-us/azure/service-bus-messaging/service-bus-dotnet-get-started-with-queues)

* Reading from [Service Bus Topics](https://docs.microsoft.com/en-us/azure/service-bus-messaging/service-bus-dotnet-how-to-use-topics-subscriptions)

## How to understand the connection state and running status of modules?

![](https://user-images.githubusercontent.com/1050213/62610481-5c55a500-b936-11e9-9011-7e4d7ddd93c9.png)

* The `green` icon means that the module is in `connected` state, i.e. the module is connected to IoT Hub. 
* The `blue` icon means that the module is in `disconnected` state.
* The text description in the right of the module means the running status of the module.
* Note: There would be a situation that the icon is blue and the running status is running. One of the example is that it is an IoT Edge module annd the module is not using SDK to connected to Edge Hub. In this case, the module is not connected to IoT Hub, but it is running.