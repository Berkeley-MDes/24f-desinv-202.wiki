## Particle Workbench:  Instructions on how to create/compile projects

1. Make a new project in Particle Workbench
	- click on the Particle Workbench extension on the left sidebar of VS code
	- scroll down to the area labeled "Code" and click on "Create new project"
	- A window will open, prompting you to select a parent folder for the project 
	- Navigate to the location you want the project to live, and click on blue button
	- VS Code will prompt you in the Command Palette to enter a project name
	- Type it in, and hit 'Enter'
	- VS Code will prompt you to verify that you want to do this; click or select 'ok' and hit 'Enter'
	- The project has now been created

1. In the explorer view on the left, open up the 'src' directory
	- click on the file with your project name, as in <myprojectname>.cpp
	- This will expose the file you are going to use for the project
	- You can start to edit the file from the boiler plate code provided, or paste in your own
	- To paste in your own, select all (command-a or control-a) and hit backspace or delete, then paste from your clipboard

1. Clean your workspace
	- Sometimes, after many compilations in VS Code, you need to clean the directory area you're working in
	- To do this, you can click on the notifications button in the bottom-right area of the screen (Bell icon) and located the notification with a message like "Your local abuild appears to be dirty.  Clean?"
	- Click the [clean] button
	- Cleaning can take some time, so please be patient

1. Set the project up
	- At the bottom of VS Code's window, you will see a status bar
	- If you have installed Particle Workbench, this will include tabs for the following
		- Active Particle [Platform]
		- Active [deviceOS Version]
		- Your Target [Device] ID/Name
	- First, click the [deviceOS Version] button and select the correct version (5.8.0 as of 9/27/24)
	- Next, click the [Platform] button and select [Photon 2 / P2]
	- Finally, click the [<select device>] button and VS Code will prompt you to enter the name int he Command Palette.  Your device name is the name you gave your device when you registered the photon2 in the Particle.io Console
	- You are now ready to compile code using the Particle Workbench!  Note that after cleaning in a new project context, you should be able to continue to compile repeatedly without cleaning, and that compilation will take far less time.

1. Connect your device
	- Connect your device via USB or to a wifi network 
	- Once connected, you can start to flash the device with firmware

1. Edit your file and compile/flash
	- Compilation can frequently be faster than flashing, so feel free to "check" your code for errors before flashing
	- If you are sure that your code is operative, go ahead and skip compilation and flash instead

