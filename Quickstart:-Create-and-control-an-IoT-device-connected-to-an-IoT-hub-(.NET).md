IoT Hub is an Azure service that enables you to ingest high volumes of telemetry from your IoT devices into the cloud and manage your devices from the cloud. In this quickstart, you will use Visual Studio IoT Toolkit to create a simulated device connected to your IoT hub and control it with a *direct method*. You can use *direct methods* to remotely change the behavior of a device connected to your IoT hub.

If you don’t have an Azure subscription, create a [free account](https://azure.microsoft.com/free/?WT.mc_id=A261C142F) before you begin.

## Prerequisites
If you haven't already done so, install the Visual Studio Code extension [Azure IoT Toolkit](https://marketplace.visualstudio.com/items?itemName=vsciot-vscode.azure-iot-toolkit). The quickstart is tested with release version 1.0.0.

The quickstart also uses a pre-written .NET applications as a simulated device application that responds to direct methods called from a back-end application. To receive the direct method calls, this application connects to a device-specific endpoint on your IoT hub.

The application is written using C#. You need the .NET Core SDK 2.1.0 or greater on your development machine. For other supported programming languages, you can refer to [IoT Hub Documentations](https://docs.microsoft.com/en-us/azure/iot-hub/quickstart-control-device-dotnet)

You can download the .NET Core SDK for multiple platforms from [.NET](https://www.microsoft.com/net/download/all).

You can verify the current version of C# on your development machine using the following command:

```cmd/sh
dotnet --version
```

Then download the sample C# project from https://github.com/Azure-Samples/azure-iot-samples-csharp/archive/master.zip and extract the ZIP archive.

## Create an IoT hub

The first step is to [create an IoT hub](https://github.com/Microsoft/vscode-azure-iot-toolkit/wiki/Create-IoT-Hub) in your subscription from VS Code. The IoT hub enables you to ingest high volumes of telemetry into the cloud from many devices. The hub then enables one or more back-end services running in the cloud to read and process that telemetry. You will also need to make a note of it's [connection string](https://github.com/Microsoft/vscode-azure-iot-toolkit/wiki/Copy-IoT-Hub-Connection-String).

1. Click **... > Create IoT Hub** at **AZURE IOT HUB DEVICES** tab, or type **Azure IoT Hub: Create IoT Hub** in [Command Palette](https://github.com/Microsoft/vscode-azure-iot-toolkit/wiki/Command-Palette).
2. Choose your subscription, resource group, and the closest deploy location to you.
3. For [Pricing and scale tier](https://azure.microsoft.com/en-us/pricing/details/iot-hub/), select the **F1 - Free** tier if it's still available on your subscription.
4. Enter the name of your IoT Hub. 
5. Wait a few minutes until the IoT Hub is created. you can see that your devices status become **No device in ...**.
6. Click **... > Copy IoT Hub Connection String** at **AZURE IOT HUB DEVICES** tab, the connection string of your current IoT Hub will be copy to your clipboard, which looks like `Hostname=...=`. You will use this **IoT Hub Connection String** later in the quickstart.

## Register a device

A device must [be registered](https://github.com/Microsoft/vscode-azure-iot-toolkit/wiki/Create-IoT-Device) with your IoT hub before it can connect. You will also need to make a note of it's [connection string](https://github.com/Microsoft/vscode-azure-iot-toolkit/wiki/Copy-Device-Connection-String)

1. Click **... > Create Device** at **AZURE IOT HUB DEVICES** tab, or type **Azure IoT Hub: Create Device** in [Command Palette](https://github.com/Microsoft/vscode-azure-iot-toolkit/wiki/Command-Palette).
2. Enter device ID as `MyDotnetDevice` and press **Enter**.
3. Wait a few seconds until the new device is created.
4. Right-click your device and select **Copy Device Connection String**, the connection string of the selected device will be copy to your clipboard, which looks like `Hostname=...=`. You will use this **Device Connection String** later in the quickstart.

## Send simulated telemetry and listen for direct method calls

The simulated device application connects to a device-specific endpoint on your IoT hub, sends simulated telemetry, and listens for direct method calls from your hub. In this quickstart, the direct method call from the hub tells the device to change the interval at which it sends telemetry. The simulated device sends an acknowledgement back to your hub after it executes the direct method.

1. In a terminal window, navigate to the root folder of the sample C# project. Then navigate to the **iot-hub\Quickstarts\simulated-device-2** folder.

2. Open the **SimulatedDevice.cs** file in a text editor of your choice.

    Replace the value of the `s_connectionString` variable with the **Device Connection String** you made a note of previously. Then save your changes to **SimulatedDevice.cs** file.

3. In the terminal window, run the following commands to install the required packages for simulated device application:

    ```cmd/sh
    dotnet restore
    ```

4. In the terminal window, run the following command to build and run the simulated device application:

    ```cmd/sh
    dotnet run
    ```

    The following screenshot shows the output as the simulated device application sends telemetry to your IoT hub:

    ![Run the simulated device](images/SimulatedDevice-1.png)

## Monitor IoT Hub D2C message in VS Code
While the device sending telemetry to your IoT hub, it is also possible to [monitor those message](https://github.com/Microsoft/vscode-azure-iot-toolkit/wiki/Monitor-IoT-Hub-D2C-Message) in VS Code.

1. Right-click your device and select **Start Monitoring D2C Message**.
2. The monitored messages will be shown in **OUTPUT > Azure IoT Toolkit** view.
3. To stop monitoring, right-click the **OUTPUT** view and select **Stop Monitoring D2C Message**.

## Invoke the direct method
The VS Code IoT Toolkit extension can also connects to the service-side endpoint on your IoT Hub and [makes direct method calls](https://github.com/Microsoft/vscode-azure-iot-toolkit/wiki/Invoke-Direct-Method) to a device through it.

1. Right-click your device and select **Invoke Direct Method**.
2. Enter the method name `SetTelemetryInterval`
3. Enter the payload `10` as the number of seconds between each telemetry sent.
4. Results will be shown in **OUTPUT > Azure IoT Toolkit** view, if success, you will see that the D2C message interval changed.

## Clean up resources
Delete the resource group from Azure portal or Azure CLI.