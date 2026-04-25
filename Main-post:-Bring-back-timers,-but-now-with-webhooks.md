I really wanted to use timers in Mealie. I agree that a timer that is not reliable on a phone is not worth having as it's important that it still works when the website is no longer in focus or the phone is locked. 

That is why I explored the option to let an active timer send webhooks to an external source to solve the reliability. In my case the external source is a native timer app on the phone. And here is what I've progressed with so far.
I brought back the previous commits that first started the work on timers; [#2508](https://github.com/mealie-recipes/mealie/pull/2508) and [#4467](https://github.com/mealie-recipes/mealie/pull/4467). And made modifications to those. 

Instruction timers are now objects so they now support labels and are linked to an instruction.
Active timers are also their own objects that are linked to an instruction timer.

Webhooks are sent on every timer action. I did not see a point in having an external timer paused, so pausing a timer in Mealie sends a delete webhook and resuming a timer sends a create webhook.

The setup I use on my android is that the webhooks are sent to macrodroid, which then sends that data as an intent on the phone. I did not manage to find a good timer app that supported deletion of timers through an intent or webhook. So I decided to create my own app to fully utilize the integration possibilities from Mealie. The integration lets Mealie fully create, update and delete timers in the timer app. The timer also displays links to get you back to the recipe step that contains the timer. The link is present in the app and in all timer notifications. So when a timer is ringing on the phone you can click “Open recipe” in the notification and that will dismiss the alarm on the phone and open the recipe in Mealie.
To avoid a timer ringing in multiple places, if Mealie senses it's still in an active screen and the timer reaches 3 seconds left, it will send out a delete webhook.
Using a webhook also makes it possible to start a timer in Mealie on a tablet in the kitchen and a timer is started in the timer app on your phone so you can leave the kitchen.

This feature is not fully complete and I would appreciate some help to finish this up as my wife will very soon give birth and I will have very limited time from now on. I have created issues for the things I can think of that are remaining.