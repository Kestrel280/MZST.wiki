The Z-Speed system is split up into four modules. A transmitter module, receiver module, a sensor module, and a feedback module. The receiver, sensor, and feedback modules are combined currently, but the logic is split up in a way such that it will be easy to separate them as more input and output devices are adopted.

## Receiver/Sensor/Feedback Module
![MZST_Rev_3_2025-May-22_03-52-small](https://github.com/user-attachments/assets/fee1726a-d3dd-4e82-91ef-163fdc6d02c6) </div>

Each receiver module is built around an [ESP32-S3](https://www.digikey.com/en/products/detail/espressif-systems/ESP32-S3-MINI-1U-N8/17728863) and a [RXM-433-KH3](https://www.digikey.com/en/products/detail/te-connectivity-linx/RXM-433-KH3/5019822). The built-in feedback module is a 5V RGB LED strip driven by logic level MOSFETs, as well as an 8-ohm speaker driven by an LM386 audio amplifier. The audio has an enable feature to cut down on unwanted noise during startup and shutdown. The "sensor module" is a capacitive touch sensor driven by a built in touch pin of the ESP32-S3. The electrode is the metal shell of the module.

Part of the way that Z Speed achieves such exceptional accuracy and precision is a low-drift TCXO, the [SIT1566](https://www.digikey.com/en/products/detail/sitime/SIT1566AC-JV-XXE-32-768D/12440209). This is hooked up to the 32K RTC pins of the ESP32 (IO15 and IO16). The clocks of all receiver modules are also synchronized as often as possible by the RF system. The RF system has a baud rate of 4600 and due to the packet construction there is a ~35ms propagation delay (see references for details). The data pins and the VT pin will be held high for 130ms after there is no more valid data being received. Despite the propagation delay, this system makes for excellent synchronization -- the encoders/decoders are entirely hardware based, so there will be very little discrepancy between modules (<100us).

The ESP32 antenna connects with a w.FL/MHF3/IPEX3 Connector, and the 433MHZ RF module uses a standard 50 ohm SMA connection.

When looking at the "front" of the board (into the USB-C connector) the BOOT button is on the right, and the RESET button is on the left.

### Schematics
<details>
  <summary>Receiver Module</summary>
  
![Screenshot 2025-05-22 110520](https://github.com/user-attachments/assets/62c506da-3a4a-4870-92f0-61ae4cb2640f)

</details>

<details>
  <summary>Feedback Module</summary>

![Screenshot 2025-05-22 114459](https://github.com/user-attachments/assets/6368d08e-8484-4ef1-b519-2e72d259f1ed)

</details>

### Pin definitions
<details>
  <summary>Feedback</summary>
  
* RED_PIN 2
* GREEN_PIN 3
* BLUE_PIN 4
* AUDIO_PIN 1
* AUDIO_EN_PIN 5

</details>
<details>
  <summary>Sensor</summary>

* CAPSENSE_PIN 7

</details>
<details>
  <summary>RF Receiver</summary>

* RF_VT 45
* RF_D0 42
* RF_D1 41
* RF_D2 40
* RF_D3 39
* RF_D4 38
* RF_D5 37
* RF_D6 36
* RF_D7 35

</details>

## Transmitter Module
The sole purpose of the transmitter module is to send RF blasts to synchronize the clocks of the receiver modules as often as possible.

The transmitter module is comparably very simple, it is based on a [Xiao ESP32-S3](https://wiki.seeedstudio.com/xiao_esp32s3_getting_started/) module, along with a [TXM-433-KH3](https://www.digikey.com/en/products/detail/te-connectivity-linx/TXM-433-KH3/4772474). It also breaks out leftover I/O pins to a button, and an LED for testing and debugging purposes.

The ESP32-S3 uses a u.FL connector and the RF connector is a standard 50 ohm SMA.

### Schematics
<details>
  <summary>Transmitter Module</summary>
  
![image](https://github.com/user-attachments/assets/ae698929-1bfc-40d7-9bb1-12daf85eff19)

</details>

### Pin definitions
<details>
  <summary>I/O</summary>
  
* USER_LED D9
* PUSHBUTTON D10

</details>
<details>
  <summary>RF</summary>

* RF_D0 D8
* RF_D1 D7
* RF_D2 D5
* RF_D3 D4
* RF_D4 D3
* RF_D5 D2
* RF_D6 D1
* RF_D7 D0
* RF_TE D6

</details>

## References and Datasheets

[ESP32-S3-MINI-1U datasheet](https://www.espressif.com/sites/default/files/documentation/esp32-s3-mini-1_mini-1u_datasheet_en.pdf)

[SIT1566AC (low-drift TCXO) datasheet](https://www.digikey.com/en/products/detail/sitime/SIT1566AC-JV-XXE-32-768D/12440209)

[RXM-433-KH3 datasheet](https://www.te.com/commerce/DocumentDelivery/DDEController?Action=srchrtrv&DocNm=RXM-433-KH3&DocType=Data+Sheet&DocLang=English&DocFormat=pdf&PartCntxt=RXM-433-KH3)

[TXM-433-KH3 datasheet](https://www.te.com/commerce/DocumentDelivery/DDEController?Action=srchrtrv&DocNm=TXM-433-KH3&DocType=Data+Sheet&DocLang=English&DocFormat=pdf&PartCntxt=TXM-433-KH3)

[RF Encoder/Decoder Chip (RF packet construction, on/off timer etc) datasheet](https://www.te.com/commerce/DocumentDelivery/DDEController?Action=showdoc&DocId=Data+Sheet%7FLICAL-EDC-DS001%7FB%7Fpdf%7FEnglish%7FENG_DS_LICAL-EDC-DS001_B.pdf%7FLICAL-EDC-DS001)

