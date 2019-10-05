# Xatkit - Alexa Platform
Welcome to the Alexa Platform for Xatkit wiki!

This platform aims to integrate **Alexa voice recognition** inside a Xatkit application, using the intent library defined in the bot to let the flow of the conversation follow its path. Deploying an Alexa skill will now be simple and fast and will be compatible with your previously developed Xatkit bots.

## Deploy a Xatkit hosted Alexa Skill

We created for you a general Alexa skill ready to use with Xatkit, deploying it will be as easy as possible. Follow [this tutorial](https://github.com/xatkit-bot-platform/xatkit-alexa-platform/wiki/Alexa-generic-Xatkit-Skill) to know how to do it.

## Connect to Ngrok

If you don't have a public domain with HTTPS certificate, [Ngrok](https://ngrok.com/) is here to help you. Follow [this tutorial](https://github.com/xatkit-bot-platform/xatkit-alexa-platform/wiki/Connect-to-Ngrok) to create a valid reachable endpoint for your skill.

## Create your Xatkit bot with Alexa Platform

### Deploy the Alexa intent provider

Adding **Alexa intent provider** to your Xatkit applications is really simple. If you haven't already, we strongly suggest you to follow the [main tutorial](https://github.com/xatkit-bot-platform/xatkit-runtime/wiki) so that you will get a good overview on how to handle the various aspects of the framework.
> Note: This tutorial will use the `AlexaBasicReply` [example](https://github.com/xatkit-bot-platform/xatkit-alexa-platform/tree/master/examples/AlexaBasicReply) to illustrate the intent provider and Reply action usage.

In your `*.execution` file you will need to add the import for the `AlexaPlatform` with the consequent declaration of the usage of the `AlexaIntentProvider`, as shown below:

```xtext
import library "AlexaBasicReply/AlexaBasicReply-Lib.xmi" as AlexaBasicReplyLib
import library "CoreLibrary"
import platform "AlexaPlatform"

use provider AlexaPlatform.AlexaIntentProvider
```
This will create a _REST Endpoint_ in Xatkit runtime on `alexa/receiver/` when you will launch it in the terminal:
```bash
[INFO]  18:42:05,358 - Registering com.xatkit.alexa.platform.io.AlexaIntentProvider@1672d2c4 in the XatkitServer
[INFO]  18:42:05,358 - Starting RuntimeEventProvider AlexaIntentProvider
```
### Use ReplyAction

We currently have only one simple action you can perform to respond to Alexa requests, which takes as an argument a `message` string. You can use it in your execution file as follows:
```xtext
on intent Basic do 
	action AlexaPlatform.Reply(message: "Hi! How are you?")
```
Note that a Reply action should always be included inside an intent action covered by the Alexa dialog flow. Otherwise, since Alexa expects a result for each request that has been sent, the `xatkit.alexa.responseNotFoundMessage` defined in the `.properties` file will be use.

# Deploy your Alexa skill
Now that you have a working and running Xatkit environment ready to talk with Alexa, head over to [this tutorial](https://github.com/xatkit-bot-platform/xatkit-alexa-platform/wiki/Alexa-generic-Xatkit-Skill) to know how to create an Alexa skill compatible with your bot.