# Experiment ___: Temperature and Humidity Monitoring Using DHT Sensor, Raspberry Pi 4 and ThingSpeak Cloud
## Name:PAVITHRA S
## Reg No:212225040298
# Aim
To interface a DHT temperature and humidity sensor with Raspberry Pi 4, process the sensor data locally, and transmit the processed data to the ThingSpeak cloud platform using HTTP communication for remote monitoring and visualization.
# Components Required
1. Raspberry Pi 4 Model B
2. DHT11 or DHT22 temperature and humidity sensor
3. 10kΩ pull-up resistor (if required by the sensor module)
4. Breadboard
5. Connecting wires
6. Internet connection through Wi-Fi or Ethernet
7. ThingSpeak cloud account
8. Python programming environment
9. Raspberry Pi OS
# Theory
The Internet of Things (IoT) enables physical devices to collect, process, and exchange data through the internet. In this experiment, Raspberry Pi 4 acts as an edge computing device that collects temperature and humidity data using a DHT sensor and sends the processed information to the ThingSpeak cloud platform.

The DHT sensor is a digital sensor used to measure environmental temperature and relative humidity.
- Temperature: Measures the surrounding air temperature in degree Celsius (°C).
- Humidity: Measures the amount of water vapour present in the air, expressed as relative humidity (%).
The Raspberry Pi 4 communicates with the DHT sensor through a digital GPIO interface. Python programming is used to read the sensor values.

Before transmitting the data to the cloud, Raspberry Pi performs local data processing. This includes checking sensor readings, validating the data, and filtering duplicate readings to avoid unnecessary cloud updates.

The processed temperature and humidity values are transmitted to ThingSpeak using HTTP GET or POST requests. ThingSpeak is an IoT cloud platform that collects, stores, analyses, and visualizes sensor data through graphical representations.

The overall system demonstrates the integration of edge computing and cloud computing. Raspberry Pi performs local data acquisition and processing, while ThingSpeak provides remote data storage and visualization.
<img width="1196" height="860" alt="image" src="https://github.com/user-attachments/assets/a0d41809-1063-4cf5-a3e5-dc713e97591c" />

# Procedure
Step 1: Configure Raspberry Pi 4
1. Switch ON Raspberry Pi 4.
2. Connect Raspberry Pi to the internet using Wi-Fi or Ethernet.
3. Open the Raspberry Pi terminal.
4. Ensure that Python is installed.
5. Install the required DHT sensor and HTTP communication libraries.
   
Step 2: Interface the DHT sensor
1. Connect the VCC pin of the DHT sensor to the 3.3V pin of Raspberry Pi.
2. Connect the GND pin of the sensor to the GND pin of Raspberry Pi.
3. Connect the DATA pin of the sensor to GPIO 4 (Physical Pin 7).
4. Connect a 10kΩ pull-up resistor between DATA and 3.3V if required.
5. Verify the sensor connections.
   
Step 3: Configure ThingSpeak Cloud
1. Open the ThingSpeak website: https://thingspeak.com
2. Create a ThingSpeak account or log in to an existing account.
3. Navigate to Channels → My Channels.
4. Create a new channel named Raspberry Pi DHT Monitoring.
5. Enable Field 1 and name it Temperature.
6. Enable Field 2 and name it Humidity.
7. Save the channel configuration.
8. Navigate to the API Keys section.
9. Copy the Write API Key for sending sensor data to the channel.
    
Step 4: Develop the Python program
1. Import the required Python libraries for GPIO communication, DHT sensor interfacing, HTTP requests, and time management.
2. Initialize the DHT sensor connected to GPIO 4.
3. Read temperature and humidity values from the sensor.
4. Validate the sensor readings to ensure that valid data is obtained.
5. Perform local data processing on Raspberry Pi.
6. Compare the current sensor readings with the previous readings to identify duplicate data.
7. If the readings are unchanged, avoid unnecessary cloud transmission.
8. If new or changed readings are detected, prepare the data for transmission.
9. Include the ThingSpeak Write API Key along with temperature and humidity values.
10. Encode the data and send it to ThingSpeak using an HTTP request.
11. Check the HTTP response to verify successful data transmission.
12. Introduce a suitable time delay before the next sensor reading.
    
Step 5: Execute the program
1. Run the Python program on Raspberry Pi 4.
2. Observe the temperature and humidity readings displayed in the terminal.
3. Verify the local data processing and duplicate filtering.
4. Check the HTTP response after transmitting the data.
5. Open the ThingSpeak channel.
6. Observe the temperature and humidity values in the respective fields.
7. Verify that the cloud graphs are updated with the received sensor readings.
   
Step 6: Verify the output
1. Observe the sensor readings in the Raspberry Pi terminal.
2. Change the surrounding temperature or humidity conditions.
3. Verify that the sensor detects the changes.
4. Check whether duplicate readings are filtered locally.
5. Confirm that updated readings are transmitted to ThingSpeak.
6. Observe the corresponding graphical representation in the cloud dashboard.

# Output
* Python code:
```
import Adafruit_DHT
import time
import urllib.request
import urllib.parse

sensor = Adafruit_DHT.DHT11
sensor_pin = 18

last_temperature = None
last_humidity = None

TEMP_THRESHOLD = 0.5
HUMIDITY_THRESHOLD = 1.0

THINGSPEAK_API_KEY = "5H7SOSASSM7C8QAX"
THINGSPEAK_URL = "https://api.thingspeak.com/update"

def update_thingspeak(temp,humidity):
    data={
        "api_key": THINGSPEAK_API_KEY,
        "field1":temp,
        "field2":humidity
    }
    
    encoded_data=urllib.parse.urlencode(data).encode()
    
    request=urllib.request.Request(
        THINGSPEAK_URL,
        data=encoded_data
    )
    try:
        response=urllib.request.urlopen(request,timeout=10)
        result=response.read().decode()
        
        if result !="0":
            print("Data uploaded to ThingSpeak")
            print("Entry ID:", result)
        else:
            print("ThingSpeak rejected the update")
    except Exception as e:
        print("cloud upload error:",e)

while True:
    print("DEVA")
    try:
        humidity, temperature = Adafruit_DHT.read(sensor,sensor_pin)
        if humidity is not None and temperature is not None:
            temperature=round(temperature,1)
            humidity=round(humidity,1)
            
            print("Temperature:", temperature,"C")
            print("Humidity:",humidity,"%")
            if last_temperature is None:
                print("First reading: Sending data")
                update_thingspeak(temperature,humidity)
                last_temperature=temperature
                last_humidity=humidity
            elif(abs(temperature-last_temperature)>=TEMP_THRESHOLD or abs(humidity - last_humidity)>=HUMIDITY_THRESHOLD):
                print("Change detected at Edge")
                print("Sending updated data to Cloud")
                update_thingspeak(temperature,humidity)
                
                last_temperature=temperature
                last_humidity=humidity
            else:
                print("No significant change")
                print("Data filtered at Edge")
                print("No Cloud upload")
                
            
        else:
            print("Sensor reading failed")
    except Exception as e:
        print("Error:",e)
    time.sleep(20)
``` 
* Circuit Connection:
<img width="1248" height="832" alt="image" src="https://github.com/user-attachments/assets/1743e379-a4af-416f-b885-3658d45218de" />

* Code Execution Output:
 <img width="1287" height="646" alt="image" src="https://github.com/user-attachments/assets/56dc67bd-3ae4-401c-81da-ade5e01a54a6" />
 
# Result
The DHT temperature and humidity sensor was successfully interfaced with Raspberry Pi 4. The sensor data was acquired and processed locally using Python programming. Duplicate data filtering was implemented to reduce unnecessary cloud transmissions. The processed temperature and humidity readings were transmitted to the ThingSpeak cloud platform using HTTP communication and successfully visualized through cloud-based graphs.
