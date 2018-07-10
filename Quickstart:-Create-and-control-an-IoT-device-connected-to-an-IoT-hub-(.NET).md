# Quickstart: Create and control an IoT device connected to an IoT hub (.NET)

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

The first step is to [create an IoT hub](https://github.com/Microsoft/vscode-azure-iot-toolkit/wiki/Create-IoT-Hub) in your subscription from VS Code. The IoT hub enables you to ingest high volumes of telemetry into the cloud from many devices. The hub then enables one or more back-end services running in the cloud to read and process that telemetry.

1. Click **... > Create IoT Hub** at **AZURE IOT HUB DEVICES** tab, or type **Azure IoT Hub: Create IoT Hub** in [Command Palette](https://github.com/Microsoft/vscode-azure-iot-toolkit/wiki/Command-Palette).
2. Select your subscription, resource group, deploy location, select pricing tier as **S1 Standard** and enter the name of your IoT Hub. 
3. Wait a few minutes until the IoT Hub is created. you can see that your devices status become **No device in ...**.

## Register a device

A device must [be registered](https://github.com/Microsoft/vscode-azure-iot-toolkit/wiki/Create-IoT-Device) with your IoT hub before it can connect.

1. Click **... > Create Device** at **AZURE IOT HUB DEVICES** tab, or type **Azure IoT Hub: Create Device** in [Command Palette](https://github.com/Microsoft/vscode-azure-iot-toolkit/wiki/Command-Palette).
2. Enter device ID as `MyDotnetDevice` and press **Enter**.
3. Wait a few seconds until the new device is created.

