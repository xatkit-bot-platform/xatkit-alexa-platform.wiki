To start deploying Alexa skills, you need to create an **Amazon Developer account**. If you don't have one already, you can create it [HERE](https://developer.amazon.com).

## Create a new Skill

To create Skills, go to your [Alexa Developer Console](https://developer.amazon.com/alexa/console/ask) and [Create new Skill](https://developer.amazon.com/alexa/console/ask/create-new-skill). Enter your new Skill name and choose **Custom** as model and later **Start from scratch** as template.

For each skill you create, you must use the `xatkit-skill.json` you can find in this repository [HERE](https://github.com/xatkit-bot-platform/xatkit-alexa-platform/tree/master/json-skill). A Skill developed to interface Xatkit has to handle each user input as a _XATKITGeneral custom slot value_ and pass it through a _GeneralIntent_. To do so, copy and paste the `xatkit-skill.json` file content in the **JSON Editor** menu you can find in the Alexa developer console.

Then, click on **Save Model** and **Build Model**. Your skill is now ready to work with Xatkit!
> Remember that you can change the **Invocation name** as you prefer. Also, for each change you do on the Skill, you must save and build the model back.

### Change permissions

If you want to ask the user for the Permissions to use its **Full Name** and store it under the `username` context value, you need to go to the **PERMISSIONS** section on the console menu and select **Full Name** under **Customer Name**.

## Add the Endpoint
To have a Skill working you need a public REST Endpoint that works over HTTPS. If you have one already, you can add it to the **Endpoint** section of the console menu, under the **HTTPS** choice, on the region(s) you prefer. Remember to save and build the model.

Otherwise, you can follow [this tutorial](https://github.com/xatkit-bot-platform/xatkit-alexa-platform/wiki/Connect-to-Ngrok) to know how to create your hosted endpoint using Ngrok

## Test your skill
Head over to the **Test** section from the Alexa developer console **topbar**. If it is the first time you open that up, you will need to change the Test permission from Off to **Development**. Now you can start talking to Xatkit through this skill, using the **Alexa simulator**!