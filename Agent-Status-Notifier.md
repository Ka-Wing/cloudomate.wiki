# Agent Status Notifier
The purpose of the agent status notifier is to create notifications and send these to a given email by means of a cron-job or by means of a call to the sendNotificationEmail() method of an AgentNotificationManager instance.

## Command line usage
To turn on the status notifier you can use the following command:
***
`cloudomate agent-status-notifier turnon --recipient <email> --minutes <x>`
***
The arguments --recipient and --minutes are optional. With --recipient you can specify the email to which to send notifications. With the --minutes command you can tel cloudomate how often a notification should be sent, for example `cloudomate agent-status-notifier --recipient test@gmail.com --minutes 2` would send a notification mail every 2 minutes to test@gmail.com. <br>
 The following command can be used to turn off the status notifier:
***
`cloudomate agent-status-notifier turnoff`
***
To view the wheter the status notifier is active or not, use the following command line command:
***
`cloudomate agent-status-notifier status`
***

## Code Usage
In order to use the notifier in code, make sure you first import the correct utility from the clousomate package as follows:
`from cloudomate.util.agent_notification_manager import AgentNotificationManager`<br>
 
Once you have imported the correct utilities you can create an instance and send a notification as follows:<br>
`notifier = AgentNotificationManager()`<br>
`notifier.sendNotificationEmail(self,from_email = None,to_email = None)`<br>
All parameters for the `sendNotificationEmail()` method are optional. The parameter `from_email` specifies the email that the notifier is to spoof and is not very relevant (we suggest you leave this as is). The parameter `to_email` can be used to specify the email to which the notification should be sent (recipient).<br>
You can also add a custom text to the notification message. Say for example an error or an extra update:<br>
`notifier = AgentNotificationManager()`<br>
`extra_custom_message = "Hello this is some extra text to append to notification"`
`notifier.setBotExtraNotification(extra_custom_message)`<br>
`notifier.sendNotificationEmail(self,from_email = None,to_email = None)`<br>

## Important notes
Some Isps block standard smtp ports or sometimes even all outgoing smtp traffic. Some VPN services will also block smtp traffic in order to prevent spamming. So in order to be sure the email from the status notifier are sent make sure of the following:
* Any aquired VPN services are off
* Your ISP does not block smtp traffic 

### Using different ports
Ussually if an ISP or VPN server is blocking standard smtp ports, you can simply bypass this by using a different port that is always open on the server trough which traffic is currently being routed. For exapmle the temrminal command:<br>
`python -m smtpd -n -c DebuggingServer localhost:1025`<br>
Would allow you to use port 1025 (if it is not used) for smtp traffic. Of course you would also need to specify this in code by for example:<br>
`s = smtplib.SMTP('localhost:1025')`
<br>

However we do not recommend this as this is not a general solution due to the fact that this would not bypass a VPN service or ISP that is blocking smtp traffic all together. Hence when switching to a vpn or connecting to a different network could have a different set of rules.