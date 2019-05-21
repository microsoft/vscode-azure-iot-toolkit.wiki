Command: **Azure IoT Hub: Start Monitoring Built-in Event Endpoint** and **Azure IoT Hub: Stop Monitoring Built-in Event Endpoint**

Right-click your device and select **Start Monitoring Built-in Event Endpoint**, the monitored messages will be shown in **OUTPUT > Azure IoT Hub Toolkit** view.

To stop monitoring, right-click the **OUTPUT** view and select **Stop Monitoring Built-in Event Endpoint**.

![monitor d2c](https://raw.githubusercontent.com/wiki/Microsoft/vscode-azure-iot-toolkit/images/monitord2c.gif)

Use below setting to show verbose info when monitoring messages:
```json
{
    "azure-iot-toolkit.showVerboseMessage": true
}
```