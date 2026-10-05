# Group 3 Small-Satellite Repository's Wiki

The following is a Wiki WVU's Small Satellite Group 3. This will include any in-depth documentations and or how-to guides for getting started. This will be periodically updated as the project goes on. 

## Getting Started

For the members of Group 3 or those that wish to understand how to use Git/GitHub, the following will be a quick guide to help you get started. 

### What is Git/GitHub
Git is a "save history" for a project, like version history in Google Docs. It records every change, who made it, and when, so you can always go back to an earlier version. It also lets many people work on the same project at once without overwriting each other's work.

GitHub is the website where that project is stored online so teams can share it. It hosts the project and allows for easier interaction with the project 

### Installing Git

##### Windows
1. Go to the [Git for Windows page]
2. Select the Standalone Installer download link for your system
3. Go to the location that you downloaded the Installer and run it
4. Once you have completed the installer, press the windows key and type "Git Bash". If this pops up then you has successfully installed git. 
5. Open "Git Bash" for the later steps
##### Mac
Step 1: Install Homebrew

1. Open the Terminal app (press Cmd + Space, type "Terminal," and press Enter).
2. Go to [Homebrew] and copy the line of text under "Install Homebrew."
3. Paste it into Terminal and press Enter.
4. If asked for your password, type it and press Enter. Nothing will show on screen as you type, which is normal.
5. This may take a while, so be patient. When it finishes, follow any "Next steps" instructions it prints, then keep Terminal open.

Step 2: Install Git

1. Go to the [Git for Mac page] and copy the Homebrew command.
2. Paste it into Terminal and press Enter. This may also take a while.
3. If it asks any questions, answer "yes."
4. To confirm it worked, type git --version and press Enter. If you see a version number, you're all set.

##### Linux 
If you are using Linux, I think you got this covered. 

### Using Git/GitHub 

Once you have installed Git we need to clone the repository. Cloning means to have a local copy of the project on your own computer. 

Step 1: Prepping your copy 

1. In the Terminal or Git Bash run the clear command 
```
clear
```
2. After you run the command go to the location that you want to save the project
3. You will then need to copy the path to that location and get to that location 
    - Windows: 
         1. Left click the file where you'll save it 
         2. then Right click the file and select "Copy as Path" 
         3. Go back to Git Bash

    - Mac: 
         1. Right click the destination
         2. Select "Copy as Pathname" 
         3. Go back to your Terminal
4. You will need to change you location to where you want your project to be. Run the following command.  
```
cd [your coped path here] 
```
```
Mac Ex: cd /Users/username/Documents/Sat_Project
Windows Ex: cd "C:\Users\username\Documents\Sat_Project"
```

Step 2: Using GitHub

1. You will need to create an GitHub account 








[Git for Windows page]:https://git-scm.com/install/windows
[Git for Mac page]:https://git-scm.com/install/mac
[Homebrew]:https://brew.sh/