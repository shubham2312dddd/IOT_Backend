IoT-Based Health Management System
An IoT-based web application designed to monitor a patient's vital health parameters in real-time. This system collects data from hardware sensors, processes it, and displays it on a user-friendly web dashboard. It also includes an alerting mechanism to notify users via Email and WhatsApp when health readings cross critical thresholds.

Build on top of thisCreate something new based on this, like an Audio Overview, web app, or timeline

🌟 Key Features
Real-Time Health Monitoring: Continuously tracks vital signs such as Heart Rate and SpO2 levels.

Web-Based Dashboard: A clean and intuitive interface built with Flask to visualize current and historical health data.

User Authentication: Secure sign-up and sign-in functionality for patients using Firebase Authentication.

Cloud Data Storage: All health data is securely stored in Google's Firebase Realtime Database.

Critical Alerts: Automatically sends alert notifications via Email and WhatsApp if vital signs go beyond a predefined safe range.

Serial Data Communication: Reads sensor data directly from a connected hardware device (like an Arduino or ESP32) via the serial port.

🛠️ Tech Stack & Hardware
Backend: Python, Flask

Frontend: HTML, CSS

Database: Firebase Realtime Database

Authentication: Firebase Authentication

Alerting: smtplib for Email, pywhatkit for WhatsApp

Hardware Communication: pyserial

Hardware (Example): Arduino/ESP32 with a MAX30100 Heart Rate and Pulse Oximeter sensor.

⚙️ System Architecture
The system operates based on a simple yet effective data flow:

Sensor Data Acquisition: The MAX30100 sensor reads the patient's heart rate and SpO2 levels.

Microcontroller Processing: An Arduino or ESP32 processes the raw sensor data.

Serial Communication: The processed data is sent to a computer via a USB serial connection.

Flask Backend: The Python script (main.py) reads the data from the serial port.

Data Processing & Alerts: The backend checks if the data exceeds critical thresholds. If it does, it triggers Email and WhatsApp alerts.

Firebase Database: The data is pushed to the Firebase Realtime Database for persistent storage.

Web Dashboard: The Flask application fetches data from Firebase and displays it on the user's dashboard in real-time.

🚀 Setup and Installation
To run this project locally, follow these steps:

1. Prerequisites:

Python 3.7 or higher

A Google Firebase account

Hardware setup (e.g., Arduino with MAX30100 sensor) ready to send data over a serial port.

A Gmail account for sending email alerts (preferably with an "App Password").

2. Clone the Repository:

git clone [https://github.com/sid0167/iot-project.git](https://github.com/sid0167/iot-project.git)
cd iot-project


3. Set up a Virtual Environment (Recommended):

# For Windows
python -m venv venv
venv\Scripts\activate

# For macOS/Linux
python3 -m venv venv
source venv/bin/activate


4. Install Dependencies:
Create a requirements.txt file with the following content:

Flask
pyrebase4
pyserial
pywhatkit


Then run:

pip install -r requirements.txt


5. Configure Firebase:

In your Firebase project console, go to Project settings > Service accounts.

Click "Generate new private key" to download your service account JSON file.

Rename this file to firebase_config.json and place it in the root directory of the project.

Also, go to the Project settings > General tab and copy your web app's Firebase configuration snippet. You will need this for the pyrebase initialization in main.py.

6. Configure Environment Variables:
Update the main.py file with your specific credentials:

Firebase Config: Replace the placeholder config dictionary with your Firebase web app credentials.

Email Credentials: Set your sender email and "App Password" for the email alert functionality.

Serial Port: Ensure the serial port (COM port on Windows, e.g., 'COM3') in the ReadSerial function matches the one your hardware is connected to.

7. Run the Application:

python main.py


Open your web browser and navigate to http://127.0.0.1:5000.

📈 Usage
Navigate to the web application.

Sign up for a new account or Sign in if you already have one.

Ensure your hardware device is connected and sending data.

Click the "Start Monitoring" button on the dashboard.

The dashboard will begin displaying your real-time heart rate and SpO2 data.

You will receive alerts on your registered email and a specified WhatsApp number if your readings are critical.

🤝 Contributing
Contributions, issues, and feature requests are welcome! Feel free to check the issues page.

This README was generated to help structure and document the project.
