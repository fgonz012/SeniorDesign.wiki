Welcome to the **Zalez Bicycle Theft Solution wiki**!

The **Zalez Bicycle Theft Solution** is a system that allows a user to track their bicycle using a smartphone application. While the system is on, the user can request their bike's location using a GUI app on their Android phone. The location of the bike will be displayed on a map integrated into the phone app. The user can also arm the system that will alert them if it is stolen and automatically begins tracking the bike for easy recovery.

![](http://i.imgur.com/Gff7hvv.png)

_**Figure 1.1** The system on board a bicycle ( middle right )_.


![](http://i.imgur.com/Pyu6TIY.png)

_**Figure 1.2** Overview of the design of the system._
#**Main Features** 
______________________________________________________________________________________________
The **Easy-to-Use GUI Phone App** allows the user to communicate with the on-board system using an Android phone application. The user is able to arm/disarm the system, track the bicycle's movement and turn the system off from the application.

![](http://i.imgur.com/zUTUkm1.png)

_**Figure 1.3** The homepage of the phone application._
______________________________________________________________________________________________

**Armed Mode** can be activated through the phone application. The user should arm the system after parking his or her bike. Afterwards, the system will periodically measure the distance it has traveled using an algorithm and if it has traveled over a certain distance then it activates **Stolen Mode**

______________________________________________________________________________________________
In **Stolen Mode** the system will send messages to the user's phone with GPS coordinate information that will be plotted on the app's Google Maps. The frequency of messages depends on the bicycle's speed as well as its distance. 


![](http://i.imgur.com/McjPCkv.jpg)

_**Figure 1.5** Tracking during stolen mode._
_______________________________________________________________________________________________
In **Parent Mode** the user is able to set a circle on Google Maps and if the bicycle leaves the radius of the circle the on board alarm will sound and it will enter **Stolen Mode**

![](http://i.imgur.com/LUlvv3V.jpg)

_**Figure 1.4** Armed mode main page where the user can set up a circle perimieter (black) and control its size with the slider._
______________________________________________________________________________________________
#**Other Features** 
The system can be powered from **three different sources** : USB, Solar Power, Dynamo. It can last up to 35 hours when armed and 15 hours when in stolen mode on a full charge.

Because communication is done via text messages, which costs money. The system employs a **smart algorithm** while in stolen mode that sends text messages only while the bike is moving. The rate of text messages  is dependent on the speed of the bike, how long it has been stolen for, and the distance from where it was stolen from. This is so that it sends the information necessary to retrieve the bike while saving as many texts messages as possible.





