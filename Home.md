Welcome to the _Adding analytics to digital assistants_ lab. You will find all the instructions need to complete this lab below.

### Step 1 - Build and Configure your app
1. Download the project https://github.com/shagreel/alexa-pizza-builder/archive/master.zip.
1. Unzip the downloaded file. (Double click on it.)
1. Open the terminal app in the project directory by right clicking on the directory and choosing "New Terminal at Folder".
![ Right click on the directory and choose "New Terminal at Folder"](https://github.com/shagreel/alexa-pizza-builder/blob/master/docs/open_term.png?raw=true)
1. Run the go command by typing `./go` in the terminal. The go command will start a two services.
   1. Your Alexa pizza building app. 
   1. A proxy to allow the Alexa service to talk to your app through the conference center firewall.

### Step 2 - Configure the service
1. Sign in at the [Amazon Developer Portal](https://developer.amazon.com/alexa/console/ask).
   * Username: ???
   * Password: ???
1. Click on a "Create Skill" button.
![Create a new skill](https://github.com/shagreel/alexa-pizza-builder/blob/master/docs/create_skill.png?raw=true)
1. Name the skill anything you want (I named mine "Summit Pizza") and click "Next."
1. Select a "Custom" skill type and click "Create Skill"
![Create a custom skill type](https://github.com/shagreel/alexa-pizza-builder/blob/master/docs/custom_skill.png?raw=true)