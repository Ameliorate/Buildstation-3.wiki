**IntelliJ:** [(Stolen from here)](https://github.com/libgdx/libgdx/wiki/Gradle-and-Intellij-IDEA#importing-your-project)

Go to `Import Project`, navigate to your project folder and select the `build.gradle` file. Hit `OK`. In the next dialog, leave all settings as they are and hit `OK` again. Intellij IDEA will now import your project. This can take a while on the first time, as it downloads the Gradle wrapper and some dependencies.

**Eclipse:** (Assuming latest)

1. Clone repo wherever.
2. Open eclipse in a new workspace.
3. Skip to #8 if you have already installed gradle plugins.
3. Help (Top bar) > Install new software...
4. In the box right of Work with: (Cerrently filled with "type or select a site"), enter http://dist.springsource.com/snapshot/TOOLS/gradle/nightly
5. Click the checkbox next to "Extensions / Gradle Intagration"
6. Click next > twice, then agree to the licence.
7. You will need to restart eclipse. Do so.
8. File > Import > Gradle > Gradle Project > Next
9. Enter where you cloned the project to next to "Root Folder:" or browse to that location.
10. Click Build Model.
11. Make sure everything has a check next to it. 
12. Next. This will get you all set up.