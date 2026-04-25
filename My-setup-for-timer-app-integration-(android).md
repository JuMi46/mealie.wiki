# 1. MacroDroid
## Triggers 
### Webhook (Url)
* Identifier: timer-webhook (name it what you want).
* Set IP Address Whitelist so only your Mealie server can trigger this.
* Save body to string value: local variable "payload".
## Actions
### JSON Parse
Local variable payload -> local variable json.
### Send Intent
* Target: Broadcast
* Action: com.jumi46.timer.ACTION_WEBHOOK
* Package: com.jumi46.timer
* Class: com.jumi46.timer.webhook.IntentReceiver
* Extra 1: Parameter name = action | Value = {lv=json[action]} | value type = String
* Extra 2: Parameter name = timerId | Value = {lv=json[timerId]} | value type = String
* Extra 3: Parameter name = completeTimeInMs | Value = {lv=json[completeTimeInMs]} | value type = Long
* Extra 4: Parameter name = message | Value = {lv=json[message]} | value type = String
* Extra 5: Parameter name = link | Value = {lv=json[recipeLink]} | value type = String

# 2. Mealie Webhooks
* I have three webhooks saved, one for each Timer Event (Started, Updated, Stopped).
* Webhook url is for MacroDroid on my phone. Copy the Url from the Webhook (Url) trigger in MacroDroid containing your own device-id and webhook identifier.
* Deep Link is disabled.

# 3. Timer app settings
* Link button text (default): Open Recipe
* Allow Intent communication: Enabled

[Link to my timer app](https://github.com/JuMi46/Timer)