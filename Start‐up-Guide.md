# Getting Started

For the members of Group 3 or those that wish to understand how to use Git/GitHub, the following will be a quick guide to help you get started. 

If you are hesitant to do this on your own, you are welcome to come and ask me for help during class time. I suggest that you install VS-Code (Part 5.1) on your computer and follow the steps to create a GitHub account (Only Step 1) before meeting with me to save some time   

#### What is Git/GitHub
Git is a "save history" for a project, like version history in Google Docs. It records every change, who made it, and when, so you can always go back to an earlier version. It also lets many people work on the same project at once without overwriting each other's work.

GitHub is the website where that project is stored online so teams can share it. It hosts the project and allows for easier interaction with the project 

## Part 1: Installing Git

#### Windows
1. Go to the [Git for Windows page]
2. Select the Standalone Installer download link for your system
3. Go to the location that you downloaded the Installer and run it
4. Once you have completed the installer, press the windows key and type "Git Bash". If this pops up then you has successfully installed git. 
5. Open "Git Bash" for the later steps
#### Mac
Step 1: Install Homebrew

1. Open the Terminal app (press Cmd + Space, type "Terminal", and press Enter).
2. Go to [Homebrew] and copy the line of text under "Install Homebrew".
3. Paste it into Terminal and press Enter.
4. If asked for your password, type it and press Enter. Nothing will show on screen as you type, which is normal.
5. This may take a while, so be patient. When it finishes, follow any "Next steps" instructions it prints, then keep Terminal open.

Step 2: Install Git

1. Go to the [Git for Mac page] and copy the Homebrew command.
2. Paste it into Terminal and press Enter. This may also take a while.
3. If it asks any questions, answer "yes".
4. To confirm it worked, type "git --version" and press Enter. If you see a version number, you're all set.
```
git --version
```

#### Linux 
If you are using Linux, I think you got this covered. 

## Part 2: Setting up your Project Location 

Once you have installed Git we need to clone the repository. Cloning means making a local copy of the project on your own computer. 

#### Step 1: Prepping your copy 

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
Mac Example: 
```
cd /Users/username/Documents/Sat_Project
```
Windows Example: 
```
cd "C:\Users\username\Documents\Sat_Project"
```

## Part 3: Setting up GitHub

#### Step 1: Create a GitHub Account
1. Create an new GitHub account
     - use your school email 
2. Sent up dual factor and use okta
   - Trust me, this will help you big time if something bad happens, I have seen it first hand
3. Creat a recovery key 
   - Save your key it in a safe place on you computer as a text file 

#### Step 2: Setup Authentication  
1. Generate an SSH key 
   - You will need to generate an SSH key. 
   - Follow the [Connect with SSH] guide till you reach step "Testing your SSH connection" 
2. Create a personal access token (PAT)
   - go to Setting -> Credentials
   - select Personal access tokens (classic)
   - then select generate new token and then select generate new token (classic)
   - fill in the token information
     - give it a unique name 
     - set expiration to no expiration
     - and then select all the options
       - if this was a "real" Repo this wouldn't be safe to do but, for this I don't care
   - you will then need copy that token into some where safe on your computer. I suggest you create a text document and save it in there
   - this will be use in the cloning of the Repository aka Repo

## Part 4: Cloning the Repo

1. If not there already go to the location that you want to save your copy of the repo in your Terminal (Mac) or Git Bash (Windows)
2. you will then need to run this command
```
git clone https://github.com/evanharbison02/Group-3-Small-Satellite-Repository-.git
```
   - the url can be found by going to the project page and selecting 
     - code -> HTTPS -> then selecting to option to copy to clipboard
3. You will then be asked to enter your GitHub Username and token
   - type your Username and press enter 
   - copy your PAT token and paste it when asked 
4. Check if a new folder has been created at that location. Run this command 
```
ls 
``` 
   - if this returns "Group-3-Small-Satellite-Repository-/" then the Repo has been cloned successfully 

## Part 5: Install VS-Code for Git

We will use VS-Code to edit our code and interact with our Repo

1. Install VS-Code on with the [following link]
2. After you install VS-Code you will need to connect your Git Hub account to it 
   - Follow [VS-Code Git Hub Setup] till you reach "setting up repository" step
3. Check if things are done creating by going to the README file with the asci art and type in the bottom your name 
4. Save then got to "Source control" section 
5. Move your mouse over the README file and select the plus sign that says "Stage Changes" 
6. There will be a text box at the top, write a short description of what you have done This is called a Commit Message 
7. Once you have writen your Commit message, you will go to the button that says Commit
   - Go to the dropdown arrow and click it
   - Then select the option that says "Commit & Push"
8. you will then see that a new dot as been added to the graph below, this is the "Commit Tree"


 
 









[Git for Windows page]:https://git-scm.com/install/windows
[Git for Mac page]:https://git-scm.com/install/mac
[Homebrew]:https://brew.sh/
[Connect with SSH]:https://docs.github.com/en/authentication/connecting-to-github-with-ssh
[following link]: https://code.visualstudio.com/
[VS-Code Git Hub Setup]: https://code.visualstudio.com/docs/sourcecontrol/github