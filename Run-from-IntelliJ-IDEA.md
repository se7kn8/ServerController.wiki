# Run from IntelliJ IDEA
This page will tell you, how you can run the ServerController from IntelliJ IDEA

#### 1. Clone the repository
* [Link to GitHub Help Article](https://help.github.com/articles/cloning-a-repository/)
#### 2. Import project in IntelliJ
* Click on *File* -> *Open* and navigate into the cloned folder. Then select the *build.gradle* file. Click on *OK* and *Open as Project*.
* In the *Import Project from Gradle*-Dialog click on *OK*.
* Wait until the download and build is finished (IntelliJ will notify you).
#### 3. Check the Project SDK
* Click on *File* and *Project Structure*
* Check if Project SDK is point to an valid JDK-8 installation.
* If it is corret close the window. If not change the SDK.
#### 4. Create Run Configuration
* Click on the menu left beside the *Run*-Button and click on *Edit Configurations*.
* Click on the green *+*-Symbol.
* Click on *Application*.
* Set the *Name* to *Start* (or something else you want)
* Set the *Main class* to *se7kn8.servercontroller.ServerController*
* Set *Use classpath of module* to *servercontroller-core_main*
* Click on *OK*
#### 5. Run
* Clock on the green *Run*-Button.