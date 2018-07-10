IoT Hub is an Azure service that enables you to ingest high volumes of telemetry from your IoT devices into the cloud and manage your devices from the cloud. In this quickstart, you will use Visual Studio IoT Toolkit to create a simulated device connected to your IoT hub and control it with a *direct method*. You can use *direct methods* to remotely change the behavior of a device connected to your IoT hub.

## Prerequisites
1. Install the Visual Studio Code extension [Azure Account](https://marketplace.visualstudio.com/items?itemName=ms-vscode.azure-account) and sign in. If you don’t have an Azure subscription, create a [free account](https://azure.microsoft.com/free/?WT.mc_id=A261C142F) before you begin.

2. Install the Visual Studio Code extension [Azure IoT Toolkit](https://marketplace.visualstudio.com/items?itemName=vsciot-vscode.azure-iot-toolkit). The quickstart is tested with release version 1.0.0.

The quickstart also uses a pre-written .NET applications as a simulated device application that responds to direct methods called from a back-end application. To receive the direct method calls, this application connects to a device-specific endpoint on your IoT hub. For other supported programming languages, you can refer to [IoT Hub Documentations](https://docs.microsoft.com/en-us/azure/iot-hub/quickstart-control-device-dotnet).

3. The application is written using C#. You need the .NET Core SDK 2.1.0 or greater on your development machine.  You can download the .NET Core SDK for multiple platforms from [.NET](https://www.microsoft.com/net/download/all).

You can verify the current version of C# on your development machine using the following command:

```cmd/sh
dotnet --version
```

## Create an IoT hub

The first step is to [create an IoT hub](https://github.com/Microsoft/vscode-azure-iot-toolkit/wiki/Create-IoT-Hub) in your subscription from VS Code. The IoT hub enables you to ingest high volumes of telemetry into the cloud from many devices. The hub then enables one or more back-end services running in the cloud to read and process that telemetry.

1. Click **... > Create IoT Hub** at **AZURE IOT HUB DEVICES** tab, or type **Azure IoT Hub: Create IoT Hub** in [Command Palette](https://github.com/Microsoft/vscode-azure-iot-toolkit/wiki/Command-Palette).

![create hub](https://raw.githubusercontent.com/wiki/Microsoft/vscode-azure-iot-toolkit/images/createhub.png)

2. Choose your subscription, resource group, and the closest deploy location to you.
3. For [Pricing and scale tier](https://azure.microsoft.com/en-us/pricing/details/iot-hub/), select the **F1 - Free** tier if it's still available on your subscription.
4. Enter the name of your IoT Hub. 
5. Wait a few minutes until the IoT Hub is created. you can see that your devices status become **No device in ...**.

![create hub res](https://raw.githubusercontent.com/wiki/Microsoft/vscode-azure-iot-toolkit/images/createhubres.png)

## Register a device

A device must [be registered](https://github.com/Microsoft/vscode-azure-iot-toolkit/wiki/Create-IoT-Device) with your IoT hub before it can connect. You will also need to make a note of it's [connection string](https://github.com/Microsoft/vscode-azure-iot-toolkit/wiki/Copy-Device-Connection-String).

1. Click **... > Create Device** at **AZURE IOT HUB DEVICES** tab, or type **Azure IoT Hub: Create Device** in [Command Palette](https://github.com/Microsoft/vscode-azure-iot-toolkit/wiki/Command-Palette).
2. Enter device ID as `MyDotnetDevice` and press **Enter**.
3. Wait a few seconds until the new device is created.
4. Right-click your device and select **Copy Device Connection String**, the connection string of the selected device will be copy to your clipboard, which looks like `Hostname=...=`. You will use this **Device Connection String** later in the quickstart.

![create device](https://raw.githubusercontent.com/wiki/Microsoft/vscode-azure-iot-toolkit/images/createdevice.png)

## Send simulated telemetry and listen for direct method calls

The simulated device application connects to a device-specific endpoint on your IoT hub, sends simulated telemetry, and listens for direct method calls from your hub. In this quickstart, the direct method call from the hub tells the device to change the interval at which it sends telemetry. The simulated device sends an acknowledgement back to your hub after it executes the direct method.

1. In VS Code, open a new folder at your own `FOLDER_PATH` and add 2 new files: 
    1. simulated-device.csproj
        ```csproj
        <Project Sdk="Microsoft.NET.Sdk">

        <PropertyGroup>
            <OutputType>Exe</OutputType>
            <TargetFramework>netcoreapp2.0</TargetFramework>
        </PropertyGroup>

        <ItemGroup>
            <PackageReference Include="Microsoft.Azure.Devices.Client" Version="1.*" />
        </ItemGroup>

        </Project>
        ```
    2. SimulatedDevice.cs
        ```csharp
        // Copyright (c) Microsoft. All rights reserved.
        // Licensed under the MIT license. See LICENSE file in the project root for full license information.

        // This application uses the Azure IoT Hub device SDK for .NET
        // For samples see: https://github.com/Azure/azure-iot-sdk-csharp/tree/master/iothub/device/samples

        using System;
        using Microsoft.Azure.Devices.Client;
        using Newtonsoft.Json;
        using System.Text;
        using System.Threading.Tasks;

        namespace simulated_device
        {
            class SimulatedDevice
            {
                private static DeviceClient s_deviceClient;

                // The device connection string to authenticate the device with your IoT hub.
                // Using the Azure CLI:
                // az iot hub device-identity show-connection-string --hub-name {YourIoTHubName} --device-id MyDotnetDevice --output table
                private readonly static string s_connectionString = "{Your device connection string here}";

                private static int s_telemetryInterval = 1; // Seconds

                // Handle the direct method call
                private static Task<MethodResponse> SetTelemetryInterval(MethodRequest methodRequest, object userContext)
                {
                    var data = Encoding.UTF8.GetString(methodRequest.Data);

                    // Check the payload is a single integer value
                    if (Int32.TryParse(data.Replace("\"",""), out s_telemetryInterval))
                    {
                        Console.ForegroundColor = ConsoleColor.Green;
                        Console.WriteLine("Telemetry interval set to {0} seconds", data);
                        Console.ResetColor();

                        // Acknowlege the direct method call with a 200 success message
                        string result = "{\"result\":\"Executed direct method: " + methodRequest.Name + "\"}";
                        return Task.FromResult(new MethodResponse(Encoding.UTF8.GetBytes(result), 200));
                    }
                    else
                    {
                        // Acknowlege the direct method call with a 400 error message
                        string result = "{\"result\":\"Invalid parameter\"}";
                        return Task.FromResult(new MethodResponse(Encoding.UTF8.GetBytes(result), 400));
                    }
                }

                // Async method to send simulated telemetry
                private static async void SendDeviceToCloudMessagesAsync()
                {
                    // Initial telemetry values
                    double minTemperature = 20;
                    double minHumidity = 60;
                    Random rand = new Random();

                    while (true)
                    {
                        double currentTemperature = minTemperature + rand.NextDouble() * 15;
                        double currentHumidity = minHumidity + rand.NextDouble() * 20;

                        // Create JSON message
                        var telemetryDataPoint = new
                        {
                            temperature = currentTemperature,
                            humidity = currentHumidity
                        };
                        var messageString = JsonConvert.SerializeObject(telemetryDataPoint);
                        var message = new Message(Encoding.ASCII.GetBytes(messageString));

                        // Add a custom application property to the message.
                        // An IoT hub can filter on these properties without access to the message body.
                        message.Properties.Add("temperatureAlert", (currentTemperature > 30) ? "true" : "false");

                        // Send the tlemetry message
                        await s_deviceClient.SendEventAsync(message);
                        Console.WriteLine("{0} > Sending message: {1}", DateTime.Now, messageString);

                        await Task.Delay(s_telemetryInterval * 1000);
                    }
                }
                private static void Main(string[] args)
                {
                    Console.WriteLine("IoT Hub Quickstarts - Simulated device. Ctrl-C to exit.\n");

                    // Connect to the IoT hub using the MQTT protocol
                    s_deviceClient = DeviceClient.CreateFromConnectionString(s_connectionString, TransportType.Mqtt);

                    // Create a handler for the direct method call
                    s_deviceClient.SetMethodHandlerAsync("SetTelemetryInterval", SetTelemetryInterval, null).Wait();
                    SendDeviceToCloudMessagesAsync();
                    Console.ReadLine();
                }
            }
        }

        ```

2. Replace the value of the `s_connectionString` variable in **SimulatedDevice.cs** with the **Device Connection String** you made a note of previously. Then save your changes to **SimulatedDevice.cs** file.

3. In the terminal window, `cd FOLDER_PATH` and run the following commands to install the required packages for simulated device application:

    ```cmd/sh
    dotnet restore
    ```

4. In the terminal window, run the following command to build and run the simulated device application:

    ```cmd/sh
    dotnet run
    ```

    The following screenshot shows the output as the simulated device application sends telemetry to your IoT hub:

    ![Run the simulated device](https://raw.githubusercontent.com/wiki/Microsoft/vscode-azure-iot-toolkit/images/simulateddevice.png)

## Monitor IoT Hub D2C message in VS Code
While the device sending telemetry to your IoT hub, it is also possible to [monitor those message](https://github.com/Microsoft/vscode-azure-iot-toolkit/wiki/Monitor-IoT-Hub-D2C-Message) in VS Code.

1. Right-click your device and select **Start Monitoring D2C Message**.

![start monitor](https://raw.githubusercontent.com/wiki/Microsoft/vscode-azure-iot-toolkit/images/startmonitor.png)

2. The monitored messages will be shown in **OUTPUT > Azure IoT Toolkit** view.
3. To stop monitoring, right-click the **OUTPUT** view and select **Stop Monitoring D2C Message**.

![stop monitor](https://raw.githubusercontent.com/wiki/Microsoft/vscode-azure-iot-toolkit/images/stopmonitor.png)

## Invoke the direct method
The VS Code IoT Toolkit extension can also connects to the service-side endpoint on your IoT Hub and [makes direct method calls](https://github.com/Microsoft/vscode-azure-iot-toolkit/wiki/Invoke-Direct-Method) to a device through it.

1. Right-click your device and select **Invoke Direct Method**.

![invoke](https://raw.githubusercontent.com/wiki/Microsoft/vscode-azure-iot-toolkit/images/invoke.png)

2. Enter the method name `SetTelemetryInterval`.
3. Enter the payload `10` as the number of seconds between each telemetry sent.
4. Results will be shown in **OUTPUT > Azure IoT Toolkit** view, if success, you will see that the D2C message interval have changed.

![invoke res](https://raw.githubusercontent.com/wiki/Microsoft/vscode-azure-iot-toolkit/images/invokeres.png)

## Clean up resources
Delete the resource group from Azure portal or Azure CLI.