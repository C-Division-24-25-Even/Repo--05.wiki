### Activity 5

|sl.No|Functions from User Perspective|Function from Designer perspective|
|-----|-------------------------------|----------------------------------|
|1|To get medicine on time to time|Storing of medicine|
|2|Customizable indication|Picking medicine from the box|
|3||Sensing the colour|
|4||Alarming Sound|
|5||Should sense the absence of medicine in the box|
|6||Digital display(time)|
|7||Number of times medicine picked per day|
|8||Through sensor|
|9||Grip to handle the medicine|

### Concept Design
|sl.No|Subfunctions|Concept 1|Concept 2|Concept 3|Concept 4|
|-----|------------|---------|----------|---------|---------|
|1|Sensing colours|photodiodes|Spectrometer|RGB sensor|CMOS Sensor|
|2|Time Indicator|Speaker|Buzzer|Siren|LED indicator|
|3|Medicine Holder|Edge Clamping|Robotic arm|Robotic Clamp|Gripper belt|
|4|Bot Movement|Linear Motion|Rotatory Motion|Cartesian Motion|Sliding Motion|
|5|Time Display|7-segment display|LCD display|DS3231|LCD Display|
|6|Communication Interface|Bluetooth Module|ESP32(Built-in WIFI)|Zigbee CC2500|Bluetooth Module|

### Morphological chart
|sl.No|Subfunction|Means 1|Means 2|Means 3|Means 4|
|-----|-----------|--------|------|-------|--------|
|1|Sensing Colours|RGB sensor![image](https://github.com/user-attachments/assets/8e215733-b609-4975-b893-e5c91444a102)|CMOS Sensors![image](https://github.com/user-attachments/assets/726c64af-ee89-4648-a5dd-3f9d0e73fdfd)|Photodiodes![image](https://github.com/user-attachments/assets/a36d0f05-f07d-4d75-8d72-6e1d7bcfeb15)|Spectrometer![image](https://github.com/user-attachments/assets/82f2b6b3-820f-4687-98b3-0bec3d4a3794)|
|2|Time indicator|Siren![image](https://github.com/user-attachments/assets/48b18dce-f678-4f4e-839d-9b5a7863828d)|Buzzer![image](https://github.com/user-attachments/assets/efd9f76c-1e72-4106-bc4f-f521a14d19f8)|Speaker![image](https://github.com/user-attachments/assets/fc14d568-94f2-446f-8198-8047ea81d5cf)|LED indicator![image](https://github.com/user-attachments/assets/ec30b3cf-faa5-4315-85ad-467ca06829b1)|
|3|Medicine holder|Robotic arm![image](https://github.com/user-attachments/assets/27712fbb-4186-4c06-bba3-b7308c155d10)|Robotic clamp|Gripper belt![image](https://github.com/user-attachments/assets/3bced500-a0e8-4763-8484-dfe8ca4e72c3)|Edge Clamping![image](https://github.com/user-attachments/assets/c3ac79be-5a1d-409d-a8c5-a9941abf2831)|
|4|Bot movement|Linear Motion![image](https://github.com/user-attachments/assets/c33ffe89-a92b-42dd-ba0d-30b10dc2cb40)|Rotatory Motion![image](https://github.com/user-attachments/assets/9edacaa6-da36-455d-8fa0-4e7c5ab36e2a)|Cartesian Motion![image](https://github.com/user-attachments/assets/a23c0b19-9762-49ce-af6a-faa68bf63583)|Sliding Motion![image](https://github.com/user-attachments/assets/7beeb5f6-9061-4b51-a2a3-224df450c6b9)|
|5|Time display|LCD Display![image](https://github.com/user-attachments/assets/a757287e-3fed-428f-834a-74491b176690)|7-Segment display![image](https://github.com/user-attachments/assets/244355f3-d65f-46eb-b200-173a5f1b9624)|DS3231(RTC)![image](https://github.com/user-attachments/assets/338a0446-042a-47d3-a5a5-7eae57f5a464)|
|6|Communication Interface|Blue tooth![image](https://github.com/user-attachments/assets/9fbb66e5-2a5a-4e58-95b8-c1e76f734152)|ESP 32![image](https://github.com/user-attachments/assets/053a1f89-5b36-4196-99fc-44c15ba34c2b)|Zigbee CC2500![image](https://github.com/user-attachments/assets/8cd8e9ff-2b85-4524-b410-200e980eda3a)|






### Function Tree
![image](https://github.com/user-attachments/assets/da737f93-5d5e-49b2-a4f6-80616c8d4d23)

## Pugh chart

### Assign weights to the objectives
|Objectives|Weights|
|----------|--------|
|safety|8|
|Usability|7|
|Portability|5|
|Storage|4|
|Cost|7|

### Pugh chart for 4 alternate designs
|Design Objective|Weights|Design 1|Design 2|Design 3|Design 4|
|----------------|-------|--------|--------|--------|---------|
|Safety|8|+|++|Datum|-|
|Usability|7|+|++|Datum|+|
|Portability|5|+|++|Datum|-|
|Storage|4|+|+|Datum|--|
|Cost|7|-|-|Datum|+|
|Score(+)||24|39|0|14|
|Score(-)||7|7|0|21|
|Total|31|17|32|0|-7|

### Design 1

![image](https://github.com/user-attachments/assets/215f75fd-6341-451c-8116-1b6e2c0ef628)

### Design 2
![image](https://github.com/user-attachments/assets/538a01f7-e76e-4e14-a79b-77a68650ea79)

### Design 3
![image](https://github.com/user-attachments/assets/f54468fc-579e-4104-b334-a7a57c54931b)

### Design 4
![image](https://github.com/user-attachments/assets/094f208b-ce9a-4f89-9ef4-082f6eab9c72)

### Function Clustering
![image](https://github.com/user-attachments/assets/2b931e53-437e-4759-968f-bf5492672616)

### Subsystem List
|sl.No|Subsystem|
|-----|---------|
|1|Selecting unit|
|2|Sensing unit|
|3|Controlling unit|

### Interaction Details
|Subsystem 1|Subsytem 2|Subsystem 3|
|-----------|----------|-----------|
|Spatial||||
|Data|Yes|Yes|
|Material||||

|Subsystem 2|Subsytem 1|Subsytem 3|
|-----------|----------|-----------|
|Spatial|Yes||
|Data||Yes|
|Material||||

|Subsystem 3|Subsystem 1|Subsystem 2|
|-----------|----------|-----------|
|Spatial|Yes||
|Data||Yes|
|Material||||