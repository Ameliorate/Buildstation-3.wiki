**IntelliJ:**

1. Gradle button along the right side of your screen > Buildstation-3 > :desktop/:server > dist
2. Check in $ClonedDirectory/desktop/build/libs/desktop-r# for the desktop
3. or in $ClonedDirectory/server/build/libs/server-r# for the server.
4. Alternitively you can use Gradle button > Buildstation-3 > dist to compile everything.


**Eclipse:** (Copied and modified from [here.](https://github.com/libgdx/libgdx/wiki/Deploying-your-application#deploy-to-windowslinuxmac-os-x))

* Right click the desktop project or the server project and select "Export"
* In the next dialog, select "Java -> Runnable Jar", click "Next"

<img src="http://libgdx.badlogicgames.com/uploads/Screen%20Shot%202013-08-23%20at%2011.12.45-xTDyPTSMu2.png" width="400"></img>
* In the next dialog, specify the launch configuration you use to start the game on the desktop from within Eclipse, and select the output JAR file name

<img src="http://libgdx.badlogicgames.com/uploads/Screen%20Shot%202013-08-23%20at%2011.16.10-0STXrLHoAH.png" width="400"></img>

* This will package all code and your assets into a single JAR file. To run the JAR file, a user can just double click it, provided she/he has Java installed.