# MQTT-Based Temperature & Humidity Data Pipeline  

---

## 1. Objective

The objective of this lab is to implement an **end-to-end IoT data pipeline** using the  
**MQTT (Message Queuing Telemetry Transport)** protocol.

In this experiment, sensor data collected from an embedded device is transmitted  
**in real time over a network**, received on the server side, and then  
**displayed and stored** for further analysis.

Through this process, we aim to understand the **Publish–Subscribe communication model**  
and to directly construct a realistic IoT data flow consisting of  
**Sensor → Broker → Server → Data Storage**.

---

## 2. System Configuration and Roles

### 2.1 Hardware Components

| Device | Role |
|---|---|
| M5Stack Core2 | Measures temperature and humidity using the AHT20 sensor and publishes data as an MQTT publisher |
| Raspberry Pi Zero W | Acts as a local sensor node with the PCT2075 temperature sensor and also runs a local MQTT subscriber |
| Instructor PC | Runs a remote (central) MQTT subscriber to monitor real-time data from multiple publishers |

---

### 2.2 Software Components

| Component | Technology |
|---|---|
| Embedded Firmware | Arduino + M5Unified |
| Sensor Interface (M5Core2) | Adafruit AHTX0 (AHT20) |
| Sensor Interface (Raspberry Pi) | PCT2075 (I2C Temperature Sensor) |
| Messaging Protocol | MQTT (Mosquitto) |
| Subscriber Implementation | Python + paho-mqtt |
| Data Storage | CSV file |

---

## 3. Overall Data Flow (Publish–Subscribe Model)

This lab is a hands-on implementation of the **MQTT Publish–Subscribe architecture**,  
supporting multiple publishers and subscribers within the same system.

1. **M5Core2 Publisher (Team9)**
   - Measures temperature and humidity using the AHT20 sensor
   - Formats sensor readings as JSON data
   - Publishes data to the MQTT topic `lab/temphum`
   - Includes the team identifier (`Team9`) as a location field

2. **Raspberry Pi Publisher (Team9_no)**
   - Measures temperature using the PCT2075 sensor via the I2C interface
   - Publishes temperature data to the same MQTT topic
   - Uses a different device identifier (`Team9_no`) to distinguish the data source

3. **MQTT Broker**
   - Runs on the instructor’s PC or Raspberry Pi
   - Receives published messages from multiple sensor nodes
   - Distributes messages to all subscribed clients
   - Decouples publishers and subscribers

4. **Python MQTT Subscribers**
   - Local subscriber: runs on the Raspberry Pi for development and verification
   - Remote subscriber: runs on the instructor’s PC for centralized monitoring
   - Subscribes to the topic `lab/temphum`
   - Displays received data in real time on the terminal
   - Stores raw data in a CSV file

This structure confirms that the system follows a true **Publish–Subscribe communication model**  
with support for **multi-publisher and multi-subscriber IoT environments**.

---

### 3.1 Data Collection (AHT20 & PCT2075)

**AHT20 Sensor (M5Stack Core2)**  
- Measures temperature and humidity  
- Acts as an embedded sensor node publisher  

![IMG_4683](https://github.com/user-attachments/assets/cd7f278a-3426-4d8f-998e-42425904d3cd)

**PCT2075 Sensor (Raspberry Pi Zero W)**  
- Measures temperature only  
- Acts as a Raspberry Pi–based local sensor publisher  

![IMG_4704](https://github.com/user-attachments/assets/fb43aaae-6607-46fb-a257-d7fdc45112e3)

---

## 4. Sensor Measurement and MQTT Publishing (M5Core2)

### 4.1 Sensor Measurement

- Sensor used: **AHT20**
- Interface: **I2C (Port A, SDA = GPIO32 / SCL = GPIO33)**
- Measured parameters:
  - Temperature (°C)
  - Humidity (%)

---

### 4.2 MQTT Message Format

![IMG_4687](https://github.com/user-attachments/assets/2b997d01-ee79-4770-8009-7164c1eeaed9)


### Field Description

- **loc**: Sensor device identifier (team name)
- **temp**: Temperature value (formatted to two decimal places)
- **hum**: Humidity value (formatted to two decimal places)

---

## 4.3 M5Core2 Operation Summary

The M5Core2 performs the following operations:

- Connects to a Wi-Fi network
- Establishes a connection to the MQTT broker
- Reads temperature and humidity data from the AHT20 sensor
- Creates a JSON-formatted payload containing sensor data
- Publishes the payload to the MQTT topic `lab/temphum`
- Displays real-time sensor values on the LCD screen

---

## 5. Server-Side MQTT Subscriber (Python)

### 5.1 Subscriber Functionality

The Python-based MQTT subscriber performs the following tasks:

- Subscribes to the MQTT topic `lab/temphum`
- Processes incoming messages by:
  - Parsing the JSON payload
  - Generating a timestamp for each received message
- Handles output by:
  - Displaying data in a table format on the terminal
  - Saving raw sensor data to a CSV file

[Raw Data](https://github.com/yuyoung02/UNLV/tree/main/20260115/raw_data)

---

### 5.2 Terminal Output

In Local Subscriber: 

![IMG_4690](https://github.com/user-attachments/assets/33089670-bec5-4d3d-9115-a70d7360102f)

In Remote Subscriber:

![IMG_4699](https://github.com/user-attachments/assets/e79f2701-428c-4825-8743-b30e41fc747c)


---

## 6. Additional Sensor on Raspberry Pi (PCT2075)

In addition to the M5Core2-based sensor node, a **PCT2075 temperature sensor** was directly connected to the Raspberry Pi via the **I2C interface**.

The PCT2075 is a **temperature-only sensor** and does not provide humidity measurements.  
To maintain compatibility with the existing data structure, the humidity field was handled separately when necessary.

---

### 6.1 Role of the PCT2075 Sensor

- Device: Raspberry Pi Zero W
- Sensor: PCT2075
- Interface: I2C (SDA, SCL)
- Measured parameter:
  - Temperature (°C)

The Raspberry Pi reads temperature data from the PCT2075 sensor and publishes the data to the MQTT broker using the same topic structure as the M5Core2-based publisher.

### 6.2 Terminal Output

In Remote Subscriber:

![IMG_4700](https://github.com/user-attachments/assets/bf5cf112-29fa-4761-a888-70e2a6fcec1b)

---

## 7. Multi-Publisher Publish–Subscribe Experiment

During the experiment, **two different publishers were executed simultaneously**:

- **Team9**:  
  - Publisher running on M5Stack Core2  
  - Sensor: AHT20 (Temperature & Humidity)

- **Team9_no**:  
  - Publisher running on Raspberry Pi  
  - Sensor: PCT2075 (Temperature only)

Both publishers transmitted data to the **same MQTT broker** and published messages to the **same topic (`lab/temphum`)**.

---

### 7.1 Verification on the Instructor’s Terminal

On the instructor’s terminal, both data streams were successfully received and displayed simultaneously.  
This confirmed that:

- Multiple publishers can publish data concurrently
- A single subscriber can receive data from multiple devices
- Publishers and subscribers remain decoupled through the MQTT broker

This experiment clearly demonstrates the scalability and flexibility of the **MQTT Publish–Subscribe architecture** in a multi-device IoT environment.

In Remote Subscriber:

![IMG_4709](https://github.com/user-attachments/assets/e5b93c3c-c4a0-43bc-a3b6-9aa4b4bc618e)

---

## 8. Results and Discussion

The successful execution of both **Team9** and **Team9_no** publishers confirmed that the system supports multi-device integration without any modification to the subscriber logic.

This highlights a key advantage of the Publish–Subscribe model:  
new devices can be added to the system without affecting existing publishers or subscribers.

---

## 9. Conclusion

This lab successfully implemented a **realistic end-to-end IoT data pipeline** using the MQTT protocol, going beyond simple sensor measurement.

By integrating both an **embedded sensor node (M5Core2 + AHT20)** and a  
**Raspberry Pi–based sensor node (PCT2075)**, the system demonstrated a  
**multi-publisher, single-subscriber Publish–Subscribe architecture**.

Multiple heterogeneous devices were able to publish data to a **common MQTT broker**,  
while a single subscriber received, displayed, and stored the data without any modification to the existing system logic.  
This reflects real-world IoT environments where scalability and modularity are essential.

By directly constructing the complete data flow:

**Sensor → Network → MQTT Broker → Server → Data Storage**

we gained a comprehensive understanding of the core concepts behind  
**MQTT-based IoT systems**, including broker-mediated communication, device decoupling,  
and the advantages of the Publish–Subscribe model for scalable IoT system design.


