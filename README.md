# IoT project:

I completed an IoT project as part of the Industrial Internet course, where an ESP32 microcontroller sends sensor data to the Azure via MQTT protocol. The data is stored in an Azure SQL Database and visualized in real-time charts using Power BI.

The project architecture is shown in the diagram below.
<img width="1500" height="200" alt="image" src="https://github.com/user-attachments/assets/0acddc4e-0b94-40e9-86c3-de760c2813d4" />


- JSON-formatted data arrives at Azure IoT Hub, which can be monitored using IoT Explorer.
<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/97a91ddf-a968-4a7d-81cb-e827ebfe389a" />


- A simple SQL table was created to store the sensor data.
- The project currently uses a single device and sensor, but the architecture is easily scalable for larger deployments.
<img width="340" height="190" alt="image" src="https://github.com/user-attachments/assets/b1247540-94e2-449f-a85e-6a6de62bbb74" />


- Azure Stream Analytics connects the IoT Hub and SQL Database, enabling seamless data flow.
<img width="437" height="213" alt="image" src="https://github.com/user-attachments/assets/3d2fa6e7-399b-42d0-91cc-0a32b728bb14" />


- Power BI queries the SQL table to display the latest measurements in real time. The latency from measurement to visualization is approximately 1–2 seconds.
<img width="606" height="322" alt="image" src="https://github.com/user-attachments/assets/d65f8a3b-e6ea-4b63-a352-bd2b7f7ec121" />


Update: I later extended the project by developing a REST API that retrieves the latest sensor reading from the Azure SQL Database. The API is hosted on Render:  
👉 [https://sensordata-api.onrender.com/viimeisin_mittaus](https://sensordata-api.onrender.com/viimeisin_mittaus)



# Used Technologies
- ESP32 microcontroller (MicroPython)
- Azure IoT Hub
- Azure Stream Analytics
- Azure SQL Database
- Power BI
- REST API (Render.com)


**Note:**
Source code is not shared publicly since the project was created for learning and portfolio purposes.  
All core functionality is explained and illustrated in this documentation.

