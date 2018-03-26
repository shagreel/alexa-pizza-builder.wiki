![header](https://github.com/shagreel/alexa-pizza-builder/raw/master/docs/footer.png)
Welcome to the _Adding analytics to digital assistants_ lab. You will find all the instructions need to complete this lab below.
# Step 1 - Create an Amazon developer account
1. Go to the [Amazon Developer Portal](https://developer.amazon.com/alexa/console/ask).
1. You can just sign in if you already have a developer account, otherwise click on "Create your Amazon Developer account".
1. Fill in your name, email and a password, then Click on "Create your Amazon Developer account".
1. There are now three tabs to fill out:
   1. Fill out your personal information. Click "Save and Continue".
   1. Accept the App Distribution Agreement. Scroll down and click "Accept and Continue".
   1. Choose "No" on both of the options on the Payments tab. Click "Save and Continue".
1.  You now have a Amazon developer account.
# Step 2 - Build and configure your app
1. Download the project https://github.com/shagreel/alexa-pizza-builder/archive/master.zip.
1. Unzip the downloaded file. (Double click on it.)
1. Open the terminal app in the project folder by right clicking on the folder and choosing "New Terminal at Folder".
![ Right click on the folder and choose "New Terminal at Folder"](https://github.com/shagreel/alexa-pizza-builder/blob/master/docs/open_term.png?raw=true)
1. Run the go command by typing `./go` in the terminal. The go command will start a two services.
   1. Your Alexa pizza building app. 
   1. A proxy to allow the Alexa service to talk to your app through the conference center firewall.
1. Take note of the app endpoint that is displayed when you start your app. You will need that value later. It will be in red and should look like `https://--------.ngrok.io/pizza`

# Step 3 - Configure the service
1. Sign in at the [Amazon Developer Portal](https://developer.amazon.com/alexa/console/ask) (⌘-Click to open in a new tab). You may already be logged in if you followed step 1.
1. Click on a "Create Skill" button.
1. Name the skill anything you want (I named mine "Summit Pizza") and click "Next".
1. Select a "Custom" skill type and click "Create Skill"
![Create a custom skill type](https://github.com/shagreel/alexa-pizza-builder/blob/master/docs/custom_skill.png?raw=true)
1. Configure the Endpoint
   1. Click on the "Endpoint" option in the left panel.
   1. Click on the "HTTPS" option.
   1. Paste the endpoint of your service in the "Default Region" text box. Your app endpoint was printed on the terminal screen when you started your app.
   1. Select the SSL certificate type that states, "My development endpoint is a sub-domain..."
   1. Click "Save Endpoints"
![Configure the Endpoint](https://github.com/shagreel/alexa-pizza-builder/blob/master/docs/endpoint.png?raw=true)
1. Configure the service model
   1. Click on the "JSON Editor" option in the left panel.
   1. Either drag and drop the "Intents.json" file from the project folder to the JSON Editor page or copy and paste the contents of the file into the text area.
   1. DO NOT click the "Save Model" button. Amazon has a bug in their editor and it breaks your model. If you do click the button, repeat step ii and then skip to step iv.
   1. Click on the "Build Model" button. This step takes a while to complete.
![Configure the model](https://github.com/shagreel/alexa-pizza-builder/blob/master/docs/model.png?raw=true)

# Step 4 - Test your app
1. Click on the "Test" tab at the top of the page.
1. Enable your service for testing.
1. Type the invocation message `summit pizza` in the input text box.
   * This is not the name of your service. The invocation message was specified in the Intents.json file.
![Configure the model](https://github.com/shagreel/alexa-pizza-builder/blob/master/docs/test.png?raw=true)
1. You will see the response that your app gives in the box below the input. You can continue to have a conversation with your app by typing new things in the text box. You can also hold down the microphone icon on the right side of the input box and speak to your app.
1. Have fun creating and ordering pizzas. You can say things like:
   * Alexa, ask summit pizza to make me a pizza
   * I'd like a thick crust.
   * What are my options?
   * Order my pizza.

# Step 5 - Add Analytics
1. From the project folder, open the pizza.js file in an editor. 
1. Find the `app.track` function.
   ```javascript
   app.track = function(request, response, type) {
   }
   ```
1. Change the function so it looks like the following (copy/paste the code).
   ```javascript
   app.track = function(request, response, type) {
     // Always track the app id and version
     request.analytics.contextData("a.AppID", "SummitPizza1.0")
     // Track the type of request, ie. Launch, Intent, Cancel, etc.
     request.analytics.contextData("RequestType", request.type());
     // If this is a new session send a launch event
     if (request.data.session.new) {
       request.analytics.contextData("a.LaunchEvent", 1);
     }
     // Hash the user id and set it as the visitor id
     request.analytics.visitorId(crypto.createHash('sha1').update(request.userId).digest('hex'));
     if (request.type() == "IntentRequest") {
       // Track the intent in the pageName variable
       request.analytics.pageName(request.data.request.intent.name);
       // Track the intent in the context data also (This could also be done with processing rules) 
       request.analytics.contextData("Intent", request.data.request.intent.name);
       if (request.data.request.intent.slots && Object.keys(request.data.request.intent.slots).length > 0) {
         var slotName;
         for (slotName in request.data.request.intent.slots) {
           // Track the slot value the customer chose
           request.analytics.contextData("Slot", request.data.request.intent.slots[slotName].value);
         }
       }
     } else {
       // If this is not an intent type store the request type in the intent variable
       request.analytics.pageName(request.type());
       request.analytics.contextData("Intent", request.type());
     }
   }
   ```
1. When you save the pizza.js file, the service will automatically restart. Now as you prepare pizza orders you will see analytics data being collected on the real-time dashboard at the front of the room.

![footer](https://github.com/shagreel/alexa-pizza-builder/raw/master/docs/footer.png)