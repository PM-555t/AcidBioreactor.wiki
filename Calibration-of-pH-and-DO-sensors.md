Datasheets for our sensors are attached, which cover overall commands and service information.
[pH_EZO_Datasheet.pdf](https://github.com/user-attachments/files/19782255/pH_EZO_Datasheet.pdf) and 
[DO_EZO_Datasheet.pdf](https://github.com/user-attachments/files/19782257/DO_EZO_Datasheet.pdf)

In our current iteration ( [commit as of this writing](https://github.com/PM-555t/AcidBioreactor/commit/3ffd8cbf150fdadebaa00a4187dde6bde1a43e42) ), the Arduino must receive a different .ino than the one which samples and transmits all sensor data.

1. Read both the datasheets. You should be familiar with the overall process of when and how to calibrate.
2. Install Arduino IDE, if you haven't already - [Arduino.cc](https://www.arduino.cc/en/software/)
3. Take the USB cable connecting the Arduino and the RasPi, unplug the RasPi end, and plug it into your laptop.
4. Open the Arduino IDE, and then open the specific Atlas .ino for the sensor you want to calibrate: [Arduino Sensor Code in our repo](https://github.com/PM-555t/AcidBioreactor/tree/main/Arduino%20Sensor%20Code)
5. In the Arduino IDE, select the COM port and board (it's an Uno). Compile and send.
6. Open the Serial Monitor with the correct baud (9600 for these). All commands will be sent and received through this terminal. Be _**very careful**_ to only send the commands listed in this page, as you could accidentally change their modes and they'll have to be hardware reset and get their addresses set again.
### 7. For the DO sensor...
* Make sure you loaded the appropriate .ino.
* Carefully remove the cap.
* Gently clean per the datasheet's instructions.
* Inject and dab electrolyte solution (we have the branded Atlas electrolyte solution); you'll just read zeroes if it goes dry.
* Reinstall the cap.
* Let sit in dry air for about 30 seconds. In the serial monitor, type `R` and hit enter to send to get a reading back. You can do this as many times as you like to see when the readings stabilize; it should stabilize above 5 or 10 mg/L.
* If it stabilizes between 10 and 25, no action needed. Otherwise, type in `cal` and hit enter, then take another reading. It should read ~9.1 now.
* Put the sensor in the provided "Zero DO" packet from Atlas and stir around a little. Once stabilized, send `cal,0` and then check readings that it's near zero.
### 8. For the pH sensor...
* Make sure you loaded the appropriate .ino.
* Stabilize sensor in pH 7, using `R` to take readings. Send `Cal,mid,7.00` and observe a little longer.
* Do the same for pH 4, using `Cal,low,4.00`.
* Do the same for pH 10, using `Cal,high,10.00`.
* You can see the calibration by sending `Slope,?`. The response format is `% match to ideal acid reading, % match to ideal base reading, mV difference from true zero`.
9. Put the transceiver .ino ([Sensor Tx v2](https://github.com/PM-555t/AcidBioreactor/tree/main/SensorTx_v2)) back on the Arduino.
10. Watch serial monitor for frames of sensor data.
11. Plug the Arduino back into the Raspberry Pi.
12. You can get creative and look for the traffic by using 'cat' with the appropriate serial device, or you can just create the tmux processes that you need and test PyLog_vX.py.
