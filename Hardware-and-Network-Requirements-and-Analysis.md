# Requirements analysis

## Application requirements

The first requirement to define is the needed update rate of position updates from the GPS tracker to sufficiently supply the backend with information.

The first variable is the maximum vehicle speed on the track. Currently, there are only slow hand cars that reach speeds up to ~20 km/h. But in the future, there are plans to deploy normal trains or a solar powered tram, which could reach speeds up to 50 - 80 km/h. 80 km/h is the maximum speed that the track is rated for.

Furthermore, we need to determine if we want to use the GPS Trackers for basic vehicle tracking or vehicle coordination on the track. For basic vehicle tracking we need fewer, less accurate position updates in comparison to central coordination of multiple vehicles. That requires many more accurate position updates and a reliable network. In addition to that, the network coverage is important for both use cases but even more for vehicle coordination.

These factors result in the following update requirement based on the use case. For simple vehicle tracking, the acceptable upper bound would be one GPS tracker update every 500m while moving. Naturally, higher update rates are better, but not mandatory. On the other hand, we need higher update rates for any kind of vehicle coordination. The upper bound for that would be on position update every 250m and in the best case even under 100m.
In every case the maximum distance that we allow a vehicle to travel between position updates depends on the specific application use-case.
We intentionally didn't define the term vehicle coordination more specifically, since it could mean a lot of advanced use-cases from safety critical warnings for track crossings and other vehicles, automatic activation of signals and barriers or even coordination of self-driving vehicles on the tracks. All of these need a reliable network connection and reliable, accurate and frequent position updates.

The time interval for position updates depends on the accuracy needed for the application and the maximum speed that vehicles will travel.  
The table below shows the needed update interval in seconds based on the distance between the GPS Updates in meters and the vehicle speed in km/h.

| Position update every: | 100m | 500m  |
| ----------------------- | ---- | ----- |
| 20km/h                  | 18s  | 90s   |
| 50km/h                  | 7.2s | 36s   |
| 80km/h                  | 4.5s | 22.5s |

## LoraWAN
LoRaWAN stands for Long Range Wide Area Network and provides low data rate wireless communication over large distances. It can be used for IoT devices (e.g. sensors) that don't need high data rates and that are located in remote places where other networks might not be available. Also the transmission modules for LoRaWAN devices are very battery efficient since they only need to transmit small amounts of data rarely.  

LoraWAN has an official limit of 1% duty cycle airtime per device. For a day with 24h (86400s), that results in 864s of transmitting time per device per day. Other network providers (e.g. The Things Network) might have a more restrictive policy. The free fair-access policy from the TTN allows for max. 30s uplink and 10 messages downlink per day per device but there is an upgrade option for paying users to increase the number of up- and downlinks per day.
LoRaWAN uses different spreading factors which range from SF7 to SF12 and each message requires a specific air-time to be sent. The air-time of a single message depends on the so called "spreading factor" which is chosen between 7 and 12. SF7 is the best spreading factor with the lowest air-time per message but only for short range transmissions. SF12 on the other hand needs more air-time per message but offers more range.

Our Digital Matter Oyster 3 LoRaWAN devices will choose the spreading factor between 7 and 12 while standing still using adaptive data rate (ADR). While in motion (in-trip) the Oyster 3 LoRaWAN will deactivate ADR and only use spreading factors of 10-12 which can be configured to a different range. A lower spreading factor can only be used if the signal strength and signal to noise ratio is good enough (e.g. if a gateway is nearby). But without a really good signal, the spreading factor in-trip should not be configured to use better spreading factors, otherwise transmissions will fail.

This table shows the air-time per message for different spreading factors and calculates the messages per day for the official limit and the Things Network policy:
![LoraWAN-Airtime](https://github.com/kieler/RailTrail/assets/36884353/f9972de4-479a-4709-a970-57ecae03b531)

### Position every 100m

- 20km/h -> every 18s -> 200 updates per hour
  - can be achieved with SF8 or SF7 (without TTN fair use policy)
- 50km/h -> every 7.2s -> 500 updates per hour
  - can be achieved with SF7 (without TTN fair use policy)
- 80km/h -> every 4.5s -> 800 updates per hour
  - could be achieved with SF7 250kbit/s bandwidth

### Position every 500m

- 20km/h -> every 90s -> 40 updates per hour
  - can be achieved with SF11 or better
  - with TTN policy: only with SF7 250kbit/s bandwidth
- 50km/h -> every 36s -> 100 updates per hour
  - can be achieved with SF9 (without TTN fair use policy)
- 80km/h -> every 22.5s -> 160 updates per hour
  - can be achieved with SF9 (without TTN fair use policy)

### Trips are not conducted 24/7
However, take these values with a grain of salt. Since vehicles (be it handcars or trains) will not travel 24/7 but rather a fraction of the day, we can send more position updates in this smaller time window. For example, if the currently deployed handcars are only used 3-6 hours per day, we can use the whole transmission "budget" for 24 hours in just 3-6 hours. Even with the fair-access-policy from TTN, we can effectively get 3.3-6.7 updates per hour (0.1-0.55 updates per minute) with SF12 and with SF7 up to 81-162 updates per hour (1.35-2.7 updates per minute). With a paid plan from TTN, the update rates will be about 24x higher if we can max out the 1% LoRaWAN limit.  
But keep in mind that while stretching LoRaWAN to its limits might be feasible for a simple tracking application, it cannot be used for an application that needs more frequent position updates.
Also, by calculating the update frequency like that, we enable the operator of the vehicles to use up the whole budget by letting vehicles drive on the track for longer than the 3-6 hours that were planned during calculation of the update frequency.

### LoRaWAN Conclusion
LoRaWAN is very useful for rarely sending small amounts of data over several kilometers wirelessly. Especially for environmental sensors that need to send measurements from a remote location (e.g. waterlevel or other sensors off-shore).  
However, for gathering real-time position data from moving vehicles, we run into the limitations of LoRaWAN very quickly.
If the application requirements are that the operator can check every few minutes where the vehicles currently are, then LoRaWAN might be used given that the network coverage is sufficient along the tracks. In the case of our test-track between Malente and Lütjenburg, there were not enough LoRaWAN gateways in the area and we would suggest installing some more along the track or ideally on top of some hills near the track. One specific location to consider are the radio-towers at the Bungsberg.
For applications that require reliable network connections and higher data rates, we would advise against the use of LoRaWAN since it is simply not suitable for those kinds of applications.

## LTE-M / NB-IoT
Long Term Evolution for Machines and NarrowBand IoT are two cellular network technologies for machine to machine communication via LTE. The two technologies are similar but have some small differences. NB-IoT is usually cheaper and devices have longer battery life while LTE-M has higher data rates (up to 1 Mbit/s), is more suitable for moving devices and has better latency.
For our test setup, the used network didn't really matter that much, since the SIM cards that we used supported roaming between networks to get the best signal.  
If we can trust the network coverage maps from Telekom, the coverage is excellent for LTE-M and good for NB-IoT at the Malente-Lütjenburg train track.  
Unfortunately LTE-M and NB-IoT are not that open for individuals for testing as LoRaWAN is through services such as The Things Network. For LTE-M and NB-IoT we had to contact Telekom as a business customer and negotiate a contract with them. We unfortunately cannot share contract details due to a non-disclosure agreement.  
Let's assume (just as an example) that we have 10 SIM cards with a data pool of 65MB per month. That is, if every SIM card is in use, a data cap of 6.5MB per SIM card per month.

The bandwidth is not a limiting factor for LTE-M/NB-IoT for our application. The bandwidth limits are 100 kbit/s for NB-IoT and 350-1000 kbit/s for LTE-M. For comparison, the bandwidth for LoRaWAN ranges from 250 bit/s to 11 kbit/s depending on the spreading factor.
We are only limited by the data cap of our contract. For more vehicles or an application that requires a higher position update rate, a contract with a higher data cap can be negotiated.

### Update rate with given data cap
The Oyster 3 LTE devices exchange about 1KB per position update via the LTE connection. We unfortunately don't know why the payloads are so big for just a position, speed, heading and some metadata, since we used the OEM server to integrate the devices and the protocol is very poorly documented. A custom server is currently in development that can communicate with the devices and forward the position updates to the application server. Maybe that gives some insights into why the payloads are so large.  

This table shows the used data for position updates every 3 minutes or every minute for a 3 hour trip and how many such trips can be made per month until the data cap is reached:

| Position update every:  | 3min  | 1min  |
| ----------------------- | ----  | ----- |
| 3 hour trip data usage  | 60KB  | 180KB |
| trips per month per SIM | 108   | 36    |

The current data cap is sufficient for testing purposes within the defined use cases shown in the table above. If we increase the update rate or the trip duration, we only need to increase the data cap of the current plan. 

### Conclusion LTE
LTE-M and NB-IoT are much more suitable for real-time applications than LoRaWAN. They offer a high enough data rate and no upper limit on transmissions per day. The only limiting factors are the data cap that can be increased with a different contract and the network coverage that seems to be very good in Germany.
So, for real-time applications and a future requirement proof solution we would advise to use LTE-M and/or NB-IoT.
In the future, we suggest to research the use of 5G technology as well. Especially mMTC (Massive Machine Type Communication) for IoT devices such as GPS trackers and uRLLC (Ultra Reliable Low Latency Communications) for autonomous driving applications.

### Digital Matter Oyster 3 LoRaWAN / LTE

The two tracker types are configurable with a custom cable (DM-Link) from the manufacturer or over-the-air. The number of configurable options varies between the two types. 

Firstly, the LoRaWAN tracker provides a rich set of configurable parameters while using the DM-Link adapter. You can configure the LoRaWAN network, accelerometer, general settings, and many more. The configuration over-the-air on the other hand is a little bit complicated. You have to construct your binary payload and schedule a downlink for the device. However, the provided documentation to create the payload is good.

The LTE tracker is not easily configurable with the DM-Link because it only configures the OEM server address and some other general parameters. On the contrary, the tracker configuration with the OEM server is straightforward and allows the user to configure every parameter to some degree. Moreover, in order to freely configure the tracker, it is necessary to implement your own OEM server. However, the documentation could use some improvement.

Now let's evaluate the two tracker types. The default accuracy of both tracker types is sufficient for our current use case of tracking vehicles. To increase precision, we could change the configuration accordingly. The main problems with the LoRaWAN tracker are the update rate and the inexplicable behavior of not sending data when the tracker is moving, which we could not debug because of the proprietary hardware. The LTE tracker, on the other hand, is able to send data while moving. The only limiting factor is currently the OEM server, which restricts the update rate so that we are not able to send more often than every 3 minutes. This could potentially be solved with a custom OEM server.