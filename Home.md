Welcome to the HushAlexa wiki!

`HushAlexa` is a very tiny workaround to Amazon alexa's very irritating and annoying announcer - `"Now playing from device XYZ@$"`. Alexa plays this when there has been no sound input to it in a 10 minute window. It has something to do with Bluetooth and low energy modes and stuff.

In essence this code plays an empty sound that lasts about 1s, every 5 minutes. I developed this fix after being frustrated and with the knowledge that Amazon doesn't give a damn what we think about this "feature". Now this fix only works for Computers as of now, so if you have the same issue with a mobile device, well I hope someone here on the internet can help you.

Some things worth mentioning:
1. You just need to download the `HushAlexa.jar` file and double click it, to start the program. You will not see anything, but it is running in the background.
2. To stop the program, go to the Task Manager and look for the process `Java(TM) Platform SE binary` and end it. I know it's not cool, but I plan on making it better by being able to minimize it to the task bar.
3. You can copy the `HushAlex.jar` file to your Startup folder, so it runs automatically when you boot up. To do this, press `Windows+R` then type `shell:startup`, and copy the jar file to this location, and you're set.

The program runs really light, takes up about 25mb of RAM and almost no processor time. It does not interfere with any media playing already. The sound file played is truly empty, so not even a faint sound can be heard. 
 
A word of caution, I haven't yet thoroughly tested how it behaves when you put your PC to sleep, so if it keeps waking your PC up from sleep, just stop the program and leave your feedback in Issues and I'll try to fix it as soon as I can.

Enjoy, and stay safe!