# Xatkit - Alexa Platform
Welcome to the Alexa Platform for Xatkit wiki!

This platform aims to integrate **Alexa voice recognition** inside a Xatkit application, using the intent library defined in the bot to let the flow of the conversation follow its path. Deploying an Alexa skill will now be simple and fast and will be compatible with your previously developed Xatkit bots.

## Deploy a Xatkit hosted Alexa Skill

We created for you a general Alexa skill ready to use with Xatkit, deploying it will be as easy as possible. Follow [this tutorial](https://github.com/xatkit-bot-platform/xatkit-alexa-platform/wiki/Alexa-generic-Xatkit-Skill) to know how to do it.

## Connect to Ngrok

If you don't have a public domain with HTTPS certificate, [Ngrok](https://ngrok.com/) is here to help you. Follow [this tutorial](https://github.com/xatkit-bot-platform/xatkit-alexa-platform/wiki/Connect-to-Ngrok) to create a valid reachable endpoint for your skill.

## Create your Xatkit bot with Alexa Platform

Adding **Alexa intent provider **to your Xatkit applications is really simple. If you haven't already, we strongly suggest you to follow the [main tutorial](https://github.com/xatkit-bot-platform/xatkit-runtime/wiki) so that you will get a good overview on how to handle the various aspects of the framework.


In your `*.execution` file you will need to add the import for the `AlexaPlatform` with the consequent declaration of the usage of the `AlexaIntentProvider`, as shown below:

