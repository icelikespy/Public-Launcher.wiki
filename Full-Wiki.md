# PublicLauncher [Xen launcher]!
_I decided to release a launcher I created some time ago, have at it and read below for everyone new to c#._

**Setup & Customizing**
1. Download Visual Studio[This button](https://visualstudio.microsoft.com), make sure it's visual studio and not vs code.
2. Wait for the installation to finish and boot it up, no need to select certain packages on installation.
3. Open Visual Studio and at the top left click __file__ then __Open__ then __project/solution__.
4. Find the folder you just downloaded from this Github and make sure it's unzipped/unpacked.
5. Select __XenLauncherGradient.sln__ and click __open__ at the bottom left.
6. On the left is solution explorer, in this double click __Form1.cs__, if you dont have solution explorer click __Ctrl+Alt+L__.
7. Double Click any button inside the view of the application, for example double click __Show players Online__.
8. This is the code portion/backend scroll all the way to the top and see the variables.
9. You can edit __ip__ to be the IP and port of your server, __discordLink__ and __websiteLink__, I wouldn't advise editing more.
10. To add a custom back ground go to __Form1.cs [Design]__ in the top and click on the background.
11. ![](https://i.gyazo.com/7625f4cd1a8442d3abcd2830f472ccd8.png)
You should see this
12. Find __BackgroundImage__ in the __Appeareance__ category/property.
13. Click on it and click the __3__ dots to the far left of the image name.
14. To change to title click on where it says __Xen__, same spot where you found the background scroll down and find __Text__ and change it to whateever
15. To change the server name click on __Xen Dev__ and do the same
16. A box should pop up, to import an image click the circle next to __Local Resource__ then __import__ and then import the image (1920x1080)
17. Click __Ok__ when the image appeares, the background should be set.

**Building the application**
![](https://i.imgur.com/7jZiGnF.png)

1. Go to this and change it from __Debug__ to __Release__
2. Go to __build__ at the top and click __Build solution__.
3. The terminal will tell you where the .exe is usually in __PublicLauncher-Master/XenLauncherGradient/bin/Release__ .
4. Only things needed to be kept here is __Xen-launcher.exe (Can be renamed), Newtonsoft.json.dll__.
5. Give the neat new launcher to who-ever you desire.

**Credits**

ラクーン#0001 on Discord for helping me with WebAPI fetching, huge help


**Thank you for viewing and you can shoot me a DM on discord if needed, IceyyM8#0816**

_Sorry the wiki is messy, it's 6AM_

_Also C# is better than lua @Astra_




