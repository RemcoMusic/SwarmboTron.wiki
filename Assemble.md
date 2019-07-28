# Assemble

This guide will explain on how to make a robot that we used for this project.  
You will have to follow the following steps to create the robot.

## Step 1 - Robot parts
For this robot you will need the following list of components:

| Part | Link | Cost |
|----------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------|
| ESP-WROOM32 | Link needs to be added | - |
| MX1508 Motor Driver | [Link](https://nl.aliexpress.com/item/32688083107.html?spm=a2g0z.search0104.3.1.46947bd2xt9jh8&ws_ab_test=searchweb0_0%2Csearchweb201602_10_10065_10068_319_317_10696_10084_453_10083_454_10618_10304_10307_10820_10821_10301_537_536_10902_10843_10059_10884_10887_321_322_10103%2Csearchweb201603_60%2CppcSwitch_0&algo_expid=8b433eda-1c91-4012-95b4-3c4186e98e11-0&algo_pvid=8b433eda-1c91-4012-95b4-3c4186e98e11) | - |
|  MCP1825S-3302E Power Regulator  | Link needs to be added | - |
| LED-Ring | Link needs to be added | - |
| Mini step down | Link needs to be added | - |
| Motors 6V 200RPM | Link needs to be added | - |

Some parts are required for the PCB that we made for this robot. We will tell a bit more about the PCB we created later on in this guide.

For a more detailed explanation go [this](https://github.com/RemcoMusic/Server-application/wiki/Parts-list) page

## Step 2 - Programming PCB
Once you got all the components including the PCB. You can solder every component on the PCB that needs to be directly soldered to it. For a more detailed look on the PCB go to [this](https://github.com/RemcoMusic/Server-application/wiki/PCB) page

Now it is time to start programming the PCB.
1. Connect the FTDI to the PCB (Insert photo)
2. Download the [robot code](https://github.com/RemcoMusic/Server-application)
3. Download & Install [Visual Studio Code(VSC)](https://code.visualstudio.com/)
4. Install the PlatformIO extension through VSC
5. Make sure you have opened the extension
6. Install the Fastled library for all projects
7. Open the project you have downloaded from GitHub (PlatformIO will recognize it as a project)
8. Build the project and make sure there are no errors
9. Now you can upload the code to the PCB

## Step 3 - Print 3D parts
The robot is made out of 3D prints.  
For a detailed explanation on how it is made go to [this](https://github.com/RemcoMusic/Server-application/wiki/3D-Prints) page

You will need to have these parts ready:

* Top
* Buttom
* LED-Ring holder
* Wheels

## Step 4 - Final Assemble
Here is a short video on how to robot is put together.

**Insert Video**