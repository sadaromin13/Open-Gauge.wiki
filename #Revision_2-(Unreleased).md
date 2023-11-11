**#Revision_2**  |    _trucksensor_rev2.ino_  
> Welcome to _Revision_2_
> > Revision_2 Should be a completely function EGT Gauge. Just to be clear it will still be a test bench and other functions may not be
> > working yet. The primary goal for this is to get the gauge to display at least one sensors data properly.

_**Hardware**_
>-_Arduino Uno_    //Future revisions will be using a Nano V3.0

>-_DIYMORE SSD1309_
>> -SPI using _Adafruit_SSD1306.h_ //No clue why it works only as a 1306 but not under 1309 libraries. I assume because it's single color.

>-_MAX6675_
> > This is to amplify and adjust the input from the K-Type thermocouple to be read by the Arduino.

>-Basic Breadboard and Leads


_**Functions**_
>Displays Values
>>-EGT      //Exhaust Gas Temperature

>>-Dummy read out

>>>-Boost    //Intake pressure above atmosphere measured in PSI

>>>-ECT      //Engine Coolant Temperature

>>>-Battery Voltage

>Flashes when maximum thresholds are met

_**Know Issues**_
>**NONFUNCTIONING, Boost, ECT, and Voltage**

>>-Non linear, this causes erratic number movements 

_**Next Update Plans**_
>Add linear number counting

>Calibrate Boost readings

>Calibrate ECT Readings

>Step voltage down to operate in vehicle

>Maybe design and 3d print #V1_Housing
