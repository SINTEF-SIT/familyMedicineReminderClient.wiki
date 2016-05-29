#User Guide

##Welcome Screen

When you open the app for the very first time, you will see the welcome screen. Here you need to create your account. Both a user and a guardian will be able to create reminders and medications for himself, but a guardian has the ability to monitor other users. This requires the accounts to be linked (read more in the [linking section](https://github.com/SINTEF-SIT/familyMedicineReminderClient/wiki/Chapter-2:-User-Guide#linking)). A guardian gets an overview of all his linked users' reminders and medications, and can also create and edit them. 

[[images/Welcome.JPG]]

##Dashboard

This is the home screen and will be the first screen you see when opening the app. This gives you a list of today's reminders to give you a quick overview to see which medicines you have taken and which you are missing. If it's not taken yet, the button will say “mark as taken”. When you press it, it will be marked as taken and show the time when it was taken. 

If you are a guardian you will see both yours and your linked users' reminders, but you can only mark your own as done.  If the linked users have not marked a reminder as taken/done, the guardian will receive a notification after a certain grace period (you can set this grace period in the settings)

MÅ HA NYTT BILDE, TIDSPUNKTET ER MONGOLOID
[[images/Dashboard.png]]


##Medication

At the medication screen you will see a list of all your medications. This is your medication cabinet where you can store all your medicine. Each medicine has a name and shows how many units you have left of each medication. When you run out of medicine, you will get a notification. To delete a medication, press the 'X' in the corner. 

[[images/Medications2.JPG]]

###Create New Medication

To create a new medication, press the '+' button. Enter a name and how many units you have of the medicine. Choose from the list which type of unit the medication has, for example pills, inhalations or mg. 

[[images/NewMedication.JPG]]

##Reminders

At the reminders screen you will see a list of all your reminders. Each reminder has a name, a time and a date. If the reminder is repeating, it will list which days the reminder goes off and an end date. If no end date is set, it will say ''Continuous'' and go on as long as the reminder is active. You can choose whether they are active or not with the switch. To delete a reminder, press the 'X' in the corner. 

BILDE AV REMINDERS, full skjerm med FAB, må fjerne ID nummeret midt på skjermen først

###Create New Reminder

To create a new reminder, press the '+' button. Enter name, date and time. 

[[images/NewReminder.JPG]]

If you want the reminder to go off more than one time, set the 'Repetition' switch on and two more fields will appear. Set an end date for when the reminder should stop going off (optional), and choose which days you want to be reminded.

[[images/RepeatReminder.JPG]]

If the reminder is a reminder to take one of your medicines, turn on the 'Attach medication' switch and choose the medicine from the list. In the 'Dosage' field, you set how many units of the medicine you should take when the reminder occur. 

##Linking

If you want to link a guardian with a user, the participants must navigate to the linking screen. The user will have an ID on his screen which the guardian types into the text field on his screen. Green checkmark indicates success, red indicates failure. Yellow indicates that it's trying to link.

[[images/Linking.png]]

When linked, the guardian can see and edit the linked users' reminders and medication by pressing the arrow at the top of the screen. Choose the user you want to see from the dropdown menu that appears. 

[[images/LinkedUsers.png]]

For guardians, the dashboard will show all reminders that takes place today, for all the linked users. If the linked users have not marked a reminder as taken/done, the guardian will receive a notification after a certain grace period (you can set this grace period in the settings)

##Settings

With the “Notify of changes” switch, you can choose if you want to be notified of changes made by the guardian if you are a linked user, and vice versa. 
Snooze delay sets how many minutes you want the reminder to wait until it notifies you again.

Guardians can set a grace period which sets the period where you will not get a notification if the child has failed to take their medicine.

[[images/Settings.png]]