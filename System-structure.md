![Struktur](https://github.com/kieler/RailTrail/assets/78917037/ed502927-9bb7-458a-9be4-561488f7ac48)

The System consists of four major parts. 

Firstly the **Vehicle Trackers** are used to measure the vehicle's GPS position and send those (via IoT-LTE and LoRaWAN) to the backend server using a Webhook.

The backend server communicates with the **Operator Website** using a REST-API. The operator website has two purposes. Firstly it can be used for administrative tasks such as adding and removing vehicles and other entities. Secondly it shows real time information about the vehicles on the rail-tracks. That includes their positions and also information about the status of the trackers.

The **Consumer App** is for the people riding the rail vehicles. It is used to provide a user experience for the rail vehicle users and ideally gather positional information. It mainly communicates with the backend server to get the positions of vehicles around it on the track. 

The **Backend Server** is used to calculate positional data and provide information to the user interfaces.