> > 1. Objective
> > The goal is to build an end-to-end IoT data pipeline using the MQTT protocol.

> > It demonstrates sensor data collection, transmission, and visualization using M5Stack Core2 and Raspberry Pi.

> > 2. System Architecture

> > Data Flow: M5Core2 (Publisher) → Wi-Fi → Mosquitto Broker on Raspberry Pi → Python Client (Subscriber) → CSV & Visualization.


> > Hardware: M5Stack Core2 (with AHT20 sensor) and Raspberry Pi Zero W2.

> > 3. Implementation Steps

> > Broker Setup: Installed Mosquitto on Raspberry Pi and enabled remote access.
> > +1


> > Data Publishing: Programmed M5Core2 to send temperature and humidity data in JSON format to the lab/temphum topic.
> > +1


> > Data Consumption: Developed a Python script to log real-time data into a CSV file and visualize it.
> > +1


> > Advanced Task: Scaled the system to a Many-to-One architecture with multiple sensors and master nodes.

> > 4. Data Engineering Theory

> > Pre-processing: Data scientists spend over 50% of their time cleaning and preparing data.


> > Key Techniques: Handling missing values, filtering noise, scaling (normalization/standardization), and managing data/concept drift.