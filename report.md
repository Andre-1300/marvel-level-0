# Summary Report

## Task 1: 3D Printing

This task had me learning about the working of 3D printer works and the steps involved in 3D printing. 3D printers are based on the concept of additive manufacturing, where objects are built layer by layer from a digital design. There are three types of 3D printing: Fused Deposition Modelling (FDM), Stereolithography (SLA), and Selective Laser Sintering (SLS). Of these, the most commonly used method in desktop printers is Fused Deposition Modelling (FDM), where a polymer filament is melted and extruded from a nozzle onto the print bed to build the object.

Before printing, a 3D model needs to be converted into an STL (Standard Tessellated Language) file. This type of file represents the surface of the model in small tessellations or tiling. This STL file is then imported into a slicing software such as Ultimaker Cura or Creality Slicer, which converts the model into Geometric code (G-code) for the printer to read layer by layer.

While slicing, several parameters need to be set, such as nozzle temperature, bed temperature, layer height, print speed, and infill density. For PLA, the nozzle temperature is usually around 190–220°C and the bed temperature is around 50–60°C. After the required parameters are set, the G-code file is uploaded onto an SD card which is inserted into the printer to be read and printed.

---

## Task 2: API

Here, I learned about Application Programming Interfaces (APIs). An API is an interface or intermediary between two components of computer system, software, application, etc. that allows communication and exchange of data and information between the two.

For this task, as per the instructions, I created a simple weather application using the OpenWeather API. The app allows the user to enter the name of a city and retrieve the current weather information via an API request to the OpenWeather server. After processing the request, the server sends back the corresponding weather data such as temperature, humidity, and weather conditions of the mentioned city to be displayed on the webpage.

![alt text](image.png)

---

## Task 3: Working with GitHub

Working with GitHub taught me how to use the platform for collaborative purposes and why Gits are an important facet of software development and coding. Gits are version control software systems that help manage code or data, essentially containing snapshots of each version of said code or data to reference back to. GitHub is a platform that allows developers to host repositories, track changes, and contribute to projects and thereby allows real time storage of code, data and research.

As instructed, using the repository provided in the assignment, I created a fork of the repository, cloned it to my local system to work on the files, identified the issue present in the code and made the necessary changes to fix the error. In this case, there was an error in calculation. After pushing the updated code to my GitHub repository, I created a pull request, should the modifications need to be reviewed and merged into the original repository.

![alt text](image-1.png)

---

## Task 5: Build Your Own Brain – Linear Regression from Scratch

With the given California Housing dataset, I predicted the house prices using Linear Regression. First, I constructed a Linear Regression model to learn how each feature (such as income, number of rooms, and population) of the dataset affected house prices using gradient descent. Gradient descent is an algorithm that adjusts iteratively the model’s weights to minimize errors in prediction.

I then compared my custom model against SciKit-learn’s Linear Regression, a pre-built model that automatically determined the optimal weights for predictions. Both models produced similar results, therefore demonstrating that my custom model functioned correctly. I gained insight into the mechanics of linear regression by creating the model; simultaneously, I learned to appreciate scikit-learn’s faster, more convenient approach for obtaining the same predictions.

![alt text](image-2.png)

---

## Task 6: The Matrix Puzzle — Decode with NumPy & Reveal the Image

For this task, I was given a scrambled matrix to decode and to unveil the hidden image using Python. To reveal the image, I had to reshape the one-dimensional array into a two-dimensional square matrix using NumPy, and apply various transformations using Matplotlib until I found the correct orientation of the image. I used Python as the programming language, NumPy for array manipulation and reshaping, and Matplotlib to visualize the matrix as an image.

![alt text](image-3.png)

---

## Task 7: Portfolio Webpage

As instructed, I’ve created a minimal interactive webpage to showcase a bit about myself. Using HTML, CSS and JavaScript, I created an interactive card to introduce myself in a simple way. After making my webpage, I’ve pushed it into a git repository.

![alt text](image-4.png)

---

## Task 8: Writing Resource Article using Markdown

I have used Markdown to organize and write my article on simulating a burglar alarm digitally. I used `#` for the main title, `##` for the main sections, and `###` for subsections to separate different parts of the report. I have used `**` to make important terms bold, and bullet points (`-`) with bold numbers (like **1 NOT Gate**) to list the components neatly. I have also used tables to show inputs, outputs, and the truth table clearly. Using Markdown helped me structure the report properly, highlight key points, organize data, and made it easy to read and present.

Article: [Simulating a Burglar Alarm System Digitally](burglar_alarm.md)

---

## Task 9: Tinkercad

As a part of understanding Tinkercad, I simulated on the software a radar system using an ultrasonic sensor and a servo motor. After exploring the tutorials given, I built a circuit where the ultrasonic sensor measured the distance of an obstacle from it, displaying the results on the serial monitor.

Then, I enhanced the system by making it such that as the obstacle moved, the sensor would measure the distances, and a change in distance would affect the angle of the servo’s rotation.

If the distance was lesser than 25 cm, the angle of the servo motor was 0 degrees.  
If the distance was 26 – 150 cm, the angle of the servo motor was 90 degrees.  
If the distance was greater than 150 cm, the angle of the servo motor was 180 degrees.

![alt text](image-5.png)

---

## Task 10: Speed Control of DC Motor

Here, I learned how to control the speed and direction of a DC motor using an Arduino UNO and an L298N H-Bridge motor driver. First, I connected the motor, L298N driver, and Arduino, then I uploaded the code and observed the motor rotating in both directions at varying speeds. I also recorded videos demonstrating the motor’s speed control and direction changes.

![alt text](image-11.png)

---

## Task 11: LED Toggle Using ESP32

In this task, I learned how to use an ESP32 microcontroller to create a standalone web server that controls an LED connected to its GPIO pins. I first configured the Arduino IDE to support the ESP32 board and verified the setup by uploading a simple Blink program.

I then connected an LED to one of the GPIO pins with a current-limiting resistor and changed Arduino code accordingly for it to connect the ESP32 to a Wi-Fi network. The code hosted a web page with buttons to turn the LED ON or OFF, which I accessed via the ESP32’s IP address from a browser and successfully controlled the LED through the web interface.

![alt text](image-7.png)

---

## Task 12: Soldering Prerequisites

In this task, I learned the fundamentals of soldering and how to use lab equipment to assemble a basic electronic circuit. I familiarized myself with the soldering iron, flux, soldering wick, and perf board, and soldered an LED into a given perf board as practice.

![alt text](image-8.png)

---

## Task 13: 555 Astable Multivibrator

In this task, I designed and built a 555 timer circuit in astable mode to generate a square wave with a 60% duty cycle. I calculated the resistor and capacitor values required to achieve the desired duty cycle and frequency using the standard 555 timer formulas.

I assembled the circuit on a breadboard, connecting the 555 timer IC, resistors, and capacitor according to the astable configuration. After powering the circuit, I used a Digital Storage Oscilloscope (DSO) to observe the output waveform.

I verified the duty cycle by measuring the high and low times of the square wave and adjusted component values if necessary to maintain accuracy. Through this task, I gained practical experience in 555 timer design, circuit assembly, and waveform measurement using a DSO.

![alt text](image-10.png)

---

## Task 14: Karnaugh Maps and Deriving the Logic Circuit

In this task, a burglar alarm system was designed using basic logic gates and Karnaugh Maps. The system uses two inputs: Door (D) and Key (K). A truth table was first created to show all possible input combinations and the corresponding alarm output.

The alarm should turn ON only when the door is open and the key is not pressed. Using the truth table, a Karnaugh Map was drawn to simplify the Boolean expression. The simplified expression obtained was A = D · K'.

Based on this expression, a logic circuit was designed using one NOT gate and one AND gate. The key input is first inverted using the NOT gate and then combined with the door input in the AND gate. The output of the AND gate activates the alarm using an LED or buzzer.

This experiment shows how Karnaugh Maps can help simplify logic circuits in digital systems.

![alt text](image-9.png)

---

## Task 15: Active Participation

To complete this task, I participated in the IMPETUS’ Design Disaster, where the first-level challenge was to design a user-unfriendly website for a theme of our choice. I completed this level by creating the initial food ordering management website as per the requirements.

After the first submission, I reviewed and corrected the code to improve the website’s functionality and fix issues, which enabled me to advance to the second level of the competition. This process helped me practice debugging, problem-solving, and improving code quality.

Through this competition, I gained hands-on experience in web development, coding best practices, and understanding user interface design, while also learning how iterative improvements can lead to better results in technical challenges.

---

## Task 16: Datasheets Report Writing on L293D Motor Driver

In this task, I learned about the L293D motor driver IC, a versatile quadruple high-current half-H driver designed to control DC and stepper motors, relays, and solenoids. The IC can drive two motors simultaneously, control motor direction, and support speed control through PWM using its enable pins.

I studied its internal components, including H-bridge transistors for bidirectional motor control, internal diodes for back EMF protection, and logic circuits that allow microcontrollers like Arduino to manage the motor operation.

The L293D is widely applied in robotics, automation, small vehicles, and electronic circuits. Its reliability, H-bridge design, and internal protection features make it ideal for precise motor control in various projects.

Reference: [L293x Quadruple Half-H Drivers Datasheet (Rev. D)](https://www.ti.com/lit/ds/symlink/l293.pdf)
Datasheet: [L293D](datasheet.docx)

---

## Task 17: Introduction to VR

Virtual Reality (VR) creates a fully immersive, computer-generated environment where users can interact using headsets and controllers. VR relies on hardware (displays, sensors, computers), software (motion tracking, physics, environment rendering), and human perception to simulate real-world or fantastical scenarios. Applications include gaming, training, therapy, virtual tourism, and education.

VR offers immersive experiences and safe training but can cause motion sickness, high costs, and social isolation.

Augmented Reality (AR) overlays digital content onto the real world using smartphones, tablets, smart glasses, or projectors. AR enhances real-world interactions without replacing them entirely. Key applications include gaming, retail, education, and healthcare.

Both VR and AR are reshaping entertainment, learning, training, and commerce by providing immersive, interactive, and innovative experiences.

Study: [AR/VR](AR-VR.docx)