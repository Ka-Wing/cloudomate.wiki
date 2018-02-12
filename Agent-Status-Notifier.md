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