## Content:

### [3.1 User Interface](#31-user-interface-1)

* **[3.1.1 MainActivity](#311-mainactivity)**
* **[3.1.2 Fragments](#312-fragments)**
* **[3.1.3 Adapters](#313-adapters)**
* **[3.1.4 Dialogs](#314-dialogs)**

### [3.2 Synchronization](#32-synchronization-1)

* **[3.2.1 Google Cloud Messaging](#321-google-cloud-messaging)**
* **[3.2.2 Retrofit](#322-retrofit)**
* **[3.2.3 SyncAdapter](#323-syncadapter)**
* **[3.2.4 JobManager](#324-jobmanager)**
* **[3.2.5 Linking](#325-linking)**

### [3.3 Scheduling](#33-scheduling-1)

* **[3.3.1 AlarmManager](#331-alarmmanager)**
* **[3.3.2 Notifications](#332-notifications)**

### [3.4 Storage](#23-storage-1)

* **[3.4.1 SQLite](#341-sqlite)**
* **[3.4.2 SharedPreferences](#342-sharedpreferences)**
* **[3.4.3 AccountManager](#343-accountmanager)**

## General

The Android application MyCyFAPP has a complex architecture and is tightly coupled to the backend, but it is built in a way that it with slight modifications could be made to work without a back-end. This chapter tries to present the architecture behind the client and how it is connected to various services such as the back-end and google cloud messaging service. The chapter is divided into sections concerning the different components of the application, and each section will explain the architecture the respective component, as well as how it interacts with the other components and architectural decisions.

Below is the Package Diagram of the Android application with some packages removed for simplicity. The diagram shows an overview of how the different components (separated by packages) interact with each other. Remarks: the MainActivity is the main entry point and almost every other package is dependent on it.

![Client Package Diagram](https://raw.githubusercontent.com/SINTEF-SIT/familyMedicineReminderClient/master/wiki_static/client_package_diagram.png)
> Figure: 3.0.1 Package Diagram depicting the dependencies within the application.

## 3.1 User Interface 

The applications user interface is the component which is presenting the data to the user and allows the user to interact with it. We decided to use a navigation drawer because it is thoroughly used in android stock applications, which Android users should be familiar with. It also allowed us to use Android Fragments to maintain the different screens to present to the user, this design choice was done according to good practices, even though there is some debates regarding what is the better choice. 

### 3.1.1 MainActivity

MainActivity is loaded when the application is loaded and is the main process of the application. The Activity has an unstable lifecycle which required the application to be designed  such that only user interaction relied on the Activity to be alive.  Therefore, it only contains fragment handling, receiving messages from the event bus, and presenting data when the application is in the foreground. 

> The following chapter Synchronization will describe the processes that work independently of MainActivity.

### 3.1.2 Fragments

Android Fragments have been used to represent the different views which are presented to the user, eg. Dashboard, Edit Reminder, Reminders, Settings, etc.. They are lightweight alternatives to Android Activities and allow passing data easily between different fragments, contrary to Activities which require serialising of data when passing from one Activity to another.

Upon starting the application, the mandatory MainActivity is loaded and a full screen container within the MainActivity is filled with the the WelcomeFragment upon first use, otherwise the DashboardListFragment is put in the container. Then the fragments in the container are replaced with another on user actions such as navigating in the drawer, or pressing a reminder or medication. In addition, each fragment which is replaced is put on the back stack history which lets the user go back to the previous fragment when pressing the Android back button.

### 3.1.3 Adapters

The Fragments MedicationListFragment, ReminderListFragment and DashBoardListFragment contains a RecyclerView. The RecyclerViews attaches an Adapter which is responsible for accessing the data items and making a View for each item in the dataset. The items in our case, are instances of the models Medication and Reminder. The Adapters uses ViewHolders to display the items. This is done by inflating the ViewHolder with a predefined style contained in a .xml file. 
      
Method for creating a ViewHolder for a Medication:   

    public ViewHolder onCreateViewHolder(ViewGroup parent, int viewType) {
        View view = LayoutInflater.from(parent.getContext())
                .inflate(R.layout.fragment_medication_item, parent, false);
        return new ViewHolder(view);
    }


By using RecyclerViews with Adapters, the RecyclerViews can dynamically update the ViewHolders as the data changes due to deletion, updates or synchronizing. When the data contained in a RecyclerView changes, the adapter is notified by calling:     

    recView.getAdapter().notifyDataSetChanged();

This will instantly update the displayed ViewHolders with the new data.

### 3.1.4 Dialogs

Various Dialogs are used throughout the application. For instance, the EditReminderFragment uses both a DatePickerDialog and a TimePickerDialog to let the user input their selected time and date for their Reminder. Furthermore, AlertDialogs are used to notify the user of requests such as LinkingRequests and instead of some notifications when the application is in the foreground. 

## 3.2 Synchronization 

Using a client-server architecture for the system required the application to perform synchronization operations to keep data consistent and updated on both client, server and additional clients subscribing to the data. These synchronizations also have to be performed even though the application is residing in the background or killed. Therefore, the application has been designed around the GCM listener service and using Android `BroadcastReceiver` which wakes up the application when receiving notifications.

Synchronization is built in a data driven fashion, so that receiving for instance a notification from the server will start a chain reaction of events happening in the application. The `MyGCMListenerService` class is kept alive by the Android system and receives notifications from the Google Cloud Messaging server regardless of whether the application is alive or not. It also has the ability to start the application, which is something it does to synchronize data if a notion to do so has been sent from the server to the device. For instance: A child updates his reminder and the reminder is sent to the server for storage and processing. The server stores the updated reminder and then sends a notification to all the guardians of the child telling their devices that there is an updated reminder that needs to be synchronized. The guardians receives the notification which is catched by MyGCMListenerService which starts a series of events:  `SyncAdapter` -> `Synchronizer` -> `Get reminder from server` -> `Save reminder`.

### 3.2.1 Google Cloud Messaging

![Google cloud messaging logo](https://www.drupal.org/files/project-images/gcm-logo.png)

To be able to communicate from the server to the Android client even though the application is closed, it is necessary to use the Google Cloud Messaging framework. The GCM framework starts a listener service that is kept alive by Google Play services to receive notifications from the server even if the application is killed. This way the server has a stable way of communicating with the application. 

The server sends notifications to the client and the notifications contain which operation the server wants to notify the client of, as well as any optional data. The listener then parses the data and opens the application in the background to let it synchronize or open various dialogs.

For instance, the server will send a notification to the guardian if a reminder has been forgotten and the grace period has passed. If the guardian application is closed, the Android device will route the notification to the notification drawer, or if the application is in the foreground, the incoming notification will be routed to open a dialog anywhere in the application to notify of the event.

### 3.2.2 Retrofit

![Square logo](http://logonoid.com/images/square-logo.png)

The third-party library Retrofit by Square is used to perform networking requests. The library takes care of doing the network requests on a background thread and uses callbacks to notify the application that the requests are done. In addition, it has a simple syntax which allows specifying routes to a REST API very efficiently. Below are some of the routes used in the application. They correspond to the routes on the back-end.

     /**
     * REMINDER REQUESTS
     **/
    @GET("user/{userID}/reminder")
    Call<List<TransportReminder>> getUserReminderList(@Path("userID") String userID);
    
    // @Path creates a key-pair with "userID" as the key and the String userID as the value.
    // @Body sends the whole object TransportReminder as a json-object to the server.
    @POST("user/{userID}/reminder")
    Call<TransportReminder> createReminder(@Path("userID") String userID, @Body TransportReminder reminder);

    @PUT("user/{userID}/reminder/{reminderID}")
    Call<TransportReminder> updateReminder(@Path("userID") String userID, @Path("reminderID") String reminderID, @Body TransportReminder reminder);

    @DELETE("user/{userID}/reminder/{reminderID}")
    Call<Boolean> deleteReminder(@Path("userID") String userID, @Path("reminderID") String reminderID);

The application instantiates the application by making a call to the `createRestService()` method of RestService:

        public static MyCyFAPPServiceAPI createRestService() { return createRestService(null); }

The RestService is configured to add an `authToken` to every request when such is passed to the method on instantiation. This is used for requests that needs authorisation on the server.

### 3.2.3 SyncAdapter

The Android application uses `SyncAdapter` which is a part of a framework provided by Google to handle synchronisation of data with an external server. It has one method of importance to us:

    public void onPerformSync(
            Account account,
            Bundle extras,
            String authority,
            ContentProviderClient provider,
            SyncResult syncResult)

Whenever the application calls `ContentProvider.requestSync()`, this method is the one that is invoked. Beyond this, the Android framework does not provide any tools and aids in syncing data. When a request for synchronisation is received, the SyncAdapter looks at the `notificationType` and determines a course of action:

* If a reminder was changed, a synchronisation of reminders is triggered.
* If a medication was changed, a synchronisation of medication is triggered.

As of now, the SyncAdapter also acts as a routing hub for notifications. This means that the SyncAdapter will also handle Google Cloud Messaging notifications that have to to with linking responses, notifications for forgotten medications etc. Ideally, the SyncAdapter should be purely for synchronisation and the functionality for handling other notifications should be moved elsewhere in a future release.

---

The SyncAdapter instantiates a Synchronizer object, which contains the logic for synchronising with the server. It has two methods that are of particular interest:

* `syncReminders()` is called when a notification is received about a change to the reminders on the server or whenever the user initiates a sync by refreshing the list of reminders. 

* `syncMedication()` is called when a notification is received about a change to the medications on the server or whenever the user initiates a sync by refreshing the list of medications.

Because doing synchronisation right is exceedingly hard, we use a pretty naïve and straightforward mechanism for handling conflicts. The server is treated as the master, and any changes on the data set received from the server is mirrored on the client. This means that if there are entries in the data set received by the server that are not present on the client, these are created on the client. If there are entries on the device that are not present on the server, these are removed from the client. This is far from an ideal solution, but the best we could do with the time and resources we had during this project. 


### 3.2.4 JobManager

`JobManager` is a job queueing framework by Yigit Boyar, Google employee. The framework is used to queue up and persist network calls. Even if the application is killed, or the Android device crashes, the Jobs will be persisted and retried once network connection is established again. Each REST API call has its own class extending the `Job` class which is provided by the framework. The code making the network call is put within a method called `onRun()` which is executed by the framework whenever there is an internet connection and the application is running.

The `JobManagerService` class is a singleton class that holds a JobManager instance. This instance can be retrieved by calling the static method `getJobManager()`. The JobManager instance is given a `ServerStatusChangeReceiver` as its networkUtil configuration option. This class will notify the JobManager instance whenever the application is able to connect to the server through the use of polling. Without this `ServerStatusChangeReceiver` the JobManager would busy wait for a connection to the server, wasting power. 

### 3.2.5 Linking 

Linking a child to a guardian is a process that allows the guardian to supervise the child and perform operations on the child's medication and reminder data. The process consists of sending a request from the guardian application to the server, which then sends a notification to the client which the guardian is trying to link with. The patient application needs to be open (but can be navigated to any fragment) to receive the linking request sent as a notification via GCM. The notification will open a Dialog on the application which asks the patient whether he would like to link his account with the guardian. The patient client then sends the response to the server and notifies the guardian of any response. The connection is then saved on the server and an association is made in the guardian client. The guardian may also specify an alias for the user which he linked with. The sequence is represented as a diagram below.

![Linking sequence diagram] (https://raw.githubusercontent.com/SINTEF-SIT/familyMedicineReminderClient/master/wiki_static/linking_users.png)

> Figure: 3.2.1 Sequence diagram showing the how a linking process works.

Prerequisites for linking: 

Linking a child to a guardian requires one user of the role "patient" and one user of the role "guardian". Both of the users should have their applications open during the linking.

## 3.3 Scheduling 

skriv generelt

### 3.3.1 AlarmManager

The `AlarmManager` class lets the application access the alarm services of the system. By utilizing these services, the application is able to run at some specified point in the future. When an alarm is scheduled, an Intent object is passed as a parameter. The `Intent` object provides data in the form of serialized objects.   
   
(Example) Using `AlaramManager` to schedule a daily alarm:   

    AlarmManager alarmManager = (AlarmManager) context.getSystemService(Context.ALARM_SERVICE);
    alarmManager.setRepeating(AlarmManager.RTC_WAKEUP, time, AlarmManager.INTERVAL_DAY, pendingIntent);

At the scheduled time, the application will wake up and a registered `BroadcastReceiver` picks up the `Intent` provided by the alarm. The `BroadcastReceiver` then performs an action based upon the data provided by the Intent.  


### 3.3.2 Notifications

skriv mer kanskje?

A `Notification` is a message displayed to the user outside of the application's normal user interface.
The application uses Notifications to notify the users when it's time to take their medication, and when they're
running low on a medication. 

The schedule for the `Notification` is provided by the attached `Reminder` object. The object
contains data such as start date, end date and days for when the `Notification` should be displayed to the user. `NotificationScheduler` is the class responsible for constructing and scheduling Notifcations.
The class got methods for creating various types of Notifications, as well as scheduling them using `AlarmManager`. `NotificationPublisher` is the `BroadcastReceiver` that picks up the `Intent` contained in the alarm. The class is responsible for publishing the Notifications at the right days, as well as canceling outdated Reminders.

Constructing a `Notification`:

    Notification notification = new Notification.Builder(context)
                    .setContentTitle("MYCYFAPP")
                    .setContentText(reminder.getName())
                    .setSmallIcon(R.drawable.ic_sidebar_pill)
                    .setDefaults(Notification.DEFAULT_ALL)
                    .setAutoCancel(true)
                    .addAction(R.drawable.checkmark, "Done", pendingMarkAsDoneIntent)
                    .addAction(R.drawable.ic_sidebar_alarm, "Snooze", pendingSnoozeIntent)
                    .setContentIntent(pIntent)
                    .build();
            notification.flags |= Notification.FLAG_AUTO_CANCEL;



The different types of Notifications differs in the way they handle click events.
Notifications concerned with Reminders/Medications got actions such as "Done" and "Snooze". These actions executes different types of methods, based upon the `Intent` provided by the `Notification`. `MainActivity` is responsible for handling the various Intents.

Parts of the method run in `MainActivity` when a `Notification` is clicked:

    protected void onNewIntent(Intent intent) {
            Reminder reminder = (Reminder) intent.getSerializableExtra("notification-reminder");
            String notificationAction = intent.getStringExtra("notification-action");

            if (notificationAction != null) {
                switch (notificationAction) {
                    case "notificationTake":
                        notificationScheduler.handleNotificationTakenClick(reminder);
                        break;
                    case "notificationSnooze":
                        notificationScheduler.handleNotificationSnoozeClick(reminder);
                        break;
                    case "notificationMarkAsDone":
                        notificationScheduler.handleNotificationMarkAsDoneClick(reminder);
                        break;
                }
            }
        }

## 3.4 Storage 

Skriv generelt

### 3.4.1 SQLite 

![Client Package Diagram](https://raw.githubusercontent.com/SINTEF-SIT/familyMedicineReminderClient/master/wiki_static/ER-diagram.png)
> Figure: 3.4.1 ER-Diagram of the local database

The application uses the embedded database software, `SQLite`, for storing Reminders, Medications and linked Users, locally. SQLite is the default database engine for Android, and is primarily used for storing structured data. The SQLite database serves as the application's primary persistent storage.   
   
In order to create and access the database, the application utilises a helper class called `MySQLiteHelper`. The class got methods for query execution used for adding and retrieving data from the database, and converting the data to model objects.   
   
(Example) Method for adding a `Medication` to the database:   

    public void addMedication(Medication medication) {
            SQLiteDatabase db = this.getWritableDatabase();
    
            // Prepares the statement
            ContentValues values = new ContentValues();
            values.put(COLUMN_MED_SERVER_ID, medication.getServerId());
            values.put(COLUMN_OWNER_ID, medication.getOwnerId());
            values.put(COLUMN_MED_NAME, medication.getName());
            values.put(COLUMN_MED_COUNT, medication.getCount());
            values.put(COLUMN_MED_UNIT, medication.getUnit());
    
            // Executes the query and retrieves the id of the inserted row. 
            long insertId = db.insert(TABLE_MEDICATION, null, values);
            // Sets the id of the Medication equal to insertId.
            medication.setmedId(safeLongToInt(insertId));
    
            db.close(); // Closing database connection
        }

Fragments can instantiate `MySQLiteHelper` in order to accesses the database by passing the `Activity` of the `Fragment` as an argument.   

    new MySQLiteHelper(getActivity())   

The database is accessed by various Fragments and classes. Fragments containing a `RecyclerView` (MedicationListFragment, ReminderListFragment and DashBoardListFragment) accesses the database in order to populate their adapter with model objects. The classes concerned with synchronization accesses the database to add newly synchronized data.
   
By storing the user data both locally, and externally on the server, the user is able to use most of the functionality without an internet connection. 


### 3.4.2 SharedPreferences

`SharedPreferences` is an internal key-pair storing facility within the Android system. It is used by the `AccountAdministration` fragment to store settings such as snooze delay and grace period.

    SharedPreferences.Editor editor = getActivity().getSharedPreferences("AccountSettings",
                Context.MODE_PRIVATE).edit();

### 3.4.3 AccountManager

User data such as userID, userRole ("patient"/"guardian") and json web token is stored within the Android `AccountManager` framework. This design choice was made more or less by chance and it should probably have been done without the AccountManager framework as the user data is not used anywhere outside the application itself, and it could therefore be stored in the SQLite database to more closely resemble the storage of the accounts on the server. 

The `AccountManager` is referenced through the Android system by passing the application context. Example usage from `AccountAdministrationFragment`:

    Account account = MainActivity.getAccount(context); // Gets a reference to the account.
        String userRole = AccountManager.get(context)
                .getUserData(account, "userRole"); // Gets the userRole of the specified account.