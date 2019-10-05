If you're here, it's beacause you need a fast (and free) way to obtain a public reachable Endpoint for your deployed Alexa skill that has to work with Xatkit. You can accomplish this task using the **Ngrok **service.

## Deploy Ngrok

To use the HTTPS Tunneling you need, first go to [their website](https://ngrok.com/) and **Sign up**. Then, head to the [download area](https://ngrok.com/download) and follow their **4-steps instructions** until the last one, where you have to put port **5000** instead of 80 in the command line to have Xatkit server exposed publically:

```bash
./ngrok http 5000
```

You will notice two **Forwarding** voices on the console, like this:

```bash
Forwarding                    http://xxxxxxxx.ngrok.io -> http://localhost:5000
Forwarding                    https://xxxxxxxx.ngrok.io -> http://localhost:5000
```
Copy the **https** one (_https://xxxxxxxx.ngrok.io_), go to the **Endpoint** section of your skill in the Alexa developer console, select **HTTPS** mode and paste it in the region field you desire. Under that, select the option that says
```
My development endpoint is a sub-domain of a domain that has a wildcard certificate from a certificate authority
```
Save and Build the model. Your Alexa skill is now ready to talk with Xatkit!
> Note: Ngrok service remains open until you close the terminal or restart your computer. There's need to restart it every time you restart your Xatkit bot, but every time you reload the service you need to change the endpoint on your skill.