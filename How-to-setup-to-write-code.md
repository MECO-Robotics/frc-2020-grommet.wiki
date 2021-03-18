MECO Robotics is using Java to program our robots. To write Java code, you need access to the code and an IDE (Integrated Development Environment) to change/add code. 

## Getting to the code
If your reading this page on Github, then you already have access to the code. If not, continue ...
MECO code is stored in [Github](https://github.com). Follow these steps to get started:
1. Get an account on Github
2. Send a [Slack message to Paul Foster](https://mecorobotics.slack.com/archives/DSD5YNQS2) with your user name and he'll add you to the [MECO Robotics Organization](https://github.com/MECO-Robotics). 
3. Go through the [Introduction to Github](https://lab.github.com/githubtraining/introduction-to-github) if you're not familiar with Github.

## Picking an IDE
An IDE is an application that helps you write, compile, run and test your code. Paul Foster, our programming mentor, recommends one of two approaches:
1. Use [Goorm](https://ide.goorm.io) in a web browser on ANY device with at least a 12" screen & a mouse. (_Recommended_) - This is best if you don't have a dedicated, decent windows laptop to yourself, or have a chromebook, mac, tablet, old laptop, etc.
2. Use Visual Studio Code on a somewhat decent Windows laptop - This is the best option if you have a windows laptop that was made in the last 2 years.

### Option 2 - Goorm
> NOTE: Do not do these steps until AFTER you have access to the code!
1. Goto https://ide.goorm.io and create an account
2. Create your first container(think of a container like a computer in the cloud) and change the following options:
    * **Name** - Recommend <robot-name>-<year>, such as:  grommet-2020
    * **Visibility** - Private
    * **Template** - Github. Then click Github Authorization, and pick the repository within MECO-Robotics for the correct robot year.
    * **Stack** - Blank. Select the latest OS.
3. Run the container

Congrats! you're container is running, and you should have a Ubuntu Linux command prompt that looks like `root@goorm:/workspace/...(master)# `. 

4. Now, install the Java compiler (JDK) and runtime (JRE). After you enter each command, you may need to confirm install/update using "Y" and enter. 
```
apt install openjdk-11-jdk-headless
```
5. Build the project for the first time (takes a few minutes):
```
./gradlew build
```

> YOU DID IT! You've built your first MECO Java Project. You can find the compiled Java Archive (JAR) file that is actually loaded onto the robot in this folder in the the folder tree:
![Goorm IDE Screenshot](https://github.com/MECO-Robotics/frc-2020-robot/raw/master/doc/goorm-ide-screenshot.png)
     
### Option 1 - Windows Laptop
> _Under construction_

