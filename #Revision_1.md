**#Revision_1**  |    _trucksensor.ino_
> Welcome to _Revision_1_
> > Revision_1 is a to my understanding a nonfunctioning beta. To the best of my knowledge it is a complete base code. This revision
> > certainly has flaws know flaws and potential unknown flaws. 

_**Hardware**_
>-_Arduino Uno_

>-_DIYMORE SSD1309 _
>> -SPI using _Adafruit_SSD1306.h_ //No clue why it works only as a 1306 but not under 1309 libraries. I assume because it's single color.

>-Basic Breadboard and Leads


_**Functions**_
>Displays Values
>>-EGT      //Exhaust Gas Temperature

>>-Boost    //Intake pressure above atmosphere measured in PSI

>>-ECT      //Engine Coolant Tempereture

>>-Battery Voltage

>Flashes when maximum thresholds are met

_**Know Issues**_
>**NONFUCTIONING, NOT TESTED ON EQUIPMENT, Strictly demo**

>Sensor data will be inaccurate for many reasons

>>-Non calibrated

>>-Non linear, this causes erratic number movements 

_**Next Update Plans**_
>Add linear number counting

>Figure out hardware for EGT reading, voltage boost circuit?

>Calibrate Boost readings

>Calibrate ECT Readings

>Step voltage down to be read by _Arduino_ and calibrate

>Step voltage down to operate in vehicle

>Maybe design and 3d print #V1_Housing
