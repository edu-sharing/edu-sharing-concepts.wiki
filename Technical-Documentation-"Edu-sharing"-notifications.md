# Abstract

A notiﬁcation system is required by Edu-sharing to fulfill the current needs and adapts to future use cases. Such a system has to be real-time and compatible with its technology stack, notifying the edu-sharing users almost instantly.


___

# Table of Contents




- [Introduction](#Introduction)
- [Notification service ](#Notification-Service)
- [Requirements](#Requirements)
- [Use Case](#Use-Case)
- [Components](#Components)
	- [Edu-sharing-Backend](#Edu-sharing-Backend)
	- [MySQl-Database](##MySQl-Database)
	- [Edu-sharing-Frontend](#Edu-sharing-Frontend)






----------------------------------

# Introduction 

Edu-sharing is currently supporting email delivery as the standard way of notifying users in concrete scenarios of the platform. However, a more fine-grained notification service is needed in order to allow Edu-sharing to send any type of notification to any existing device. The aim of this project is to develop a flexible UI-notification service that sends these notifications to Edu-sharing users.

<br/>


# Notification-Service 

Building a UI-time service is not an easy task. There are a lot of details going on that should be looked at carefully. These details could break essential properties, making the notification service useless. It is important to know which requirements are necessary and which are not, keeping a clean design from the beginning.

One important thing is that this service must be not a hard real-time service but a soft real-time. This means that under a high workload, the notification service could process with delay some notifications, degrading the quality of service.

__example:__  if a single Material gets 10 comments at the same time, we don't want to send 10 emails, and 10 notifications in the Web UI. We would like to somehow aggregate them and at the same time be as "real-time" as possible.


<br/>
<br/>

## Requirements

 - Notification service must send notifications to other channels (e-mail, UI-notification)

 - Notification service must allow users to deactivate notification, or to choose in which channels he/she want to be notified.

 - Notification service must be extensible, and easy for extending later.

<br/>

# Use-Case

For simplicity, we will be focusing on the comment of a material (This will work also for every event we want to create a notification). After a User view a material the next option is to comment on this material, When the user makes a comment, the Edu-sharing backend will create a notification like the example below.

![alt text](https://github.com/edu-sharing/edu-sharing-concepts/raw/main/basicNotify.png)


<br/><br/>

# Components

The notification service must be part of the Edu-sharing system. For this approach, we need both parts of the Edu-sharing system to develop the notification service, the Edu-sharing backend, which will be in Java, and the Edu-sharing frontend, which will be in Angular (Typescript).

<br/>

## Edu-sharing-Backend
Since we want to have a service application and depend directly on Edu-sharing, we will need to add some service in the existing Edu-sharing backend, in order to provide a notification.

We need in the backend to create some services that make it possible to generate a notification. The services will look like the following: <br/>

* Since notification will be saved into DB, we need to create a service for __CRUD__ operation with database:

  ```java
  // notificationService.java  

	// Service  to create notifications
	createNotification(NotificationObject)

	// Service  to delete a notification
	deleteNotification(NotificationID)

	//Service  to get a  notification
	getNotification(NotificationID)

	//Service  to get all  notifications
	getNotifications()

  ```


* We need to create a service for the notification channel,  for __CRUD__ operation with database:

	```java
	// notificationChannelService.java
	// for now we will have 2 different channels
	// EMAIL notification
	// UI notification

	// Service  to save, or update channel into DB
	createChannel(userID,ChannelObject)

	//Service  to get channels for a specific user
	getChannels(userID)
	```

* If a single Material gets 10 comments at the same time, we don't want to send 10 emails. We would like to somehow aggregate them and at the same time be as "real-time" as possible.
We need a listen or job/process to distribute notifications for each user that choose to get notification by email.

	```java
	// notificationListens.java

	// this method will check for new notifications into DB and will send email to each user
	onNotification() 
	```


* We need a create a controller that communicates with Fron-end through RestAPI.
	```java
	 // notificationController.java  a Controller to communicate with Front-end
	// Public API (Service that communicate will frontEnd)

	// Create notification type  
	// Email 
	// UI Notification. 

	// This endpoint will create what type of notification User want to have.
	// POST /createNotification
	createChannels(channel)

	//Mark as read. Mark a notification as read, so the system will not send same notification again after is read
	// POST /notification/?action=read&NotificationID={NotificationID}
	markAsRead(action, NotificationID)

	//get all notifications, User want to have all notification 
	// GET /notifications/{userId}
	getAllNotifications(userId)

	//get notification, User want to get specific notification 
	// GET /queue/{notificationId}/
	getNotification(NotificationId)
	```


<br/>

<br/>

## MySQl-Database

In Edu-sharing, for now, the fastest way to save and retrieve data is the Mysql database, since the ElasticSearch is not yet implemented as default, the notification system will use Mysql as a database. The notifications schema will look like the below.

```sql
-- Create a new table called 'Notification'

CREATE TABLE NotificationTable
(
	notificationID INT NOT NULL PRIMARY KEY, -- primary key column
	type [NVARCHAR](50) NOT NULL,  -- This field will keep what type of Notification events is,  example: COMMENT,SHARE,RATE, etc.
	date [TIMESTAMP] NOT NULL DEFAULT CURRENT_TIMESTAMP, -- Time when notfication is created
	url [NVARCHAR](50) NOT NULL, -- keep the URL of material payload [TEXT] NOT NULL, -- or Message 
	receiverId[TEXT] NOT NULL, -- user will send receive the notification (Only userId will be saved)  example: 01b7e1c1-64bc-4d18-87ac-650a427a24ab
	originatorId [NVARCHAR](50) NOT NULL, -- user which create specific event example: 01b7e1c1-64bc-4d18-87ac-650a427a24ab (user1)
	isRead [BOOLEAN] NOT NULL , -- Flag that check if user has read this notification | false=not read || true=read

); GO

-- create channel table 

CREATE TABLE ChannelTable 
( 
   channelID INT NOT NULL PRIMARY KEY, -- primary key column 
   date [TIMESTAMP] NOT NULL DEFAULT CURRENT_TIMESTAMP, 
   type [NVARCHAR] (50) NULL,      -- This field will keep what type of Notification is example: Email,UI-notification etc.
   isActivated [BOOLEAN] NOTNULL -- this field will keep a boolean true/false for each type of notification, example: if user choose to get notification for COMMENTS this can be true
   userID [TEXT] NOT NULL 

); GO 
```

*P.S Type of notification (COMMENT, SHARE,......), will be configurable through the __client.config.xml__, so every institution that will use Edu-sharing will choose what type of notification events wants to have.*

<br/>

__Example :__

  * NotificationTable :

  | channelId  | type  | date  | url | receiverId | originatorId | isRead |
| --------------- | --------------- | --------------- | --------------- | --------------- |--------------- |--------------- |
| 1 | COMMENT | 2021-01-20 03:14:07| https://example/edu-sharing/components/render/8b343767-bcae-41cf-af07-4c3aaa0ea57s | 04a78547-43f4-4419-a54d-1dcd80d5026a| 01b7e1c1-64bc-4d19-87fc-650g427a24ae | false|
| 2 | COMMENT | 2021-01-19 03:14:07| https://example/edu-sharing/components/render/8b343767-bcae-41cf-af07-3c3aaa0ea77d | 1b7e1c1-64bc-4d18-87ac-650a427a24ab	| 01b7e1c1-64bc-4d18-87fc-650a427a24ac | true|

 * ChannelTable : 

 | notificationID  | type  | date  | isActivated | userID | 
| --------------- | --------------- | --------------- | --------------- | --------------- |
| 1 | COMMENT | 2021-01-20 03:14:07|  false| 01b7e1c1-64bc-4d18-87fc-650a427a24ac
| 2 | SHARE | 2021-01-19 03:14:07| true| 1b7e1c1-64bc-4d18-87ac-650a427a24ab

## Edu-sharing-Frontend

Since Edu-sharing-Frontend exists we need to add some functionality, for this approach we need:

-  In the appearing section, a new icon for displaying the notifications, with a popup that the user can see and select, Each notification will provide a URL, (for example: for comments URL will go-to material that has been commented)

	__example :__  
	
	![alt text](https://github.com/edu-sharing/edu-sharing-concepts/raw/main/notification-popup.png)

-  new dialog for configuration channels, So User can configure what kind of notification he/she will want to retrieve (Possible: User want to not retrieve any notification)

	__example :__

	![alt text](https://github.com/edu-sharing/edu-sharing-concepts/raw/main/ui-notification.png)



For Frontend we will use the RestAPI to communicates with the backend.

For this, we need to create a service and a model that makes possible communications.

```javascript
   // first we need models
   // notification-model.ts

   export interface NotificationChannel{
       channelID : int;
       date : Date;
       type: string;
       isActivated: boolean;
       userId: string;
   }

   export interface Notification{
       notificationID : int;
       date : Date;
       type: string;
       url: String;
       receiverId: string;
       originatorId : string;
       isRead: boolean;
   }


	// I have created a interface for CRUD operation with backend through REST-API, and we need to be implemented.
	// InotificationService.ts

	export interface InotificationService{
		// Configure notification Channel
		createNotificationChannel(t: NotificationChannel): Observable<NotificationChannel>;
		// mark a notification as READ
		markAsRead(id: Int,action: String): Observable<any>;   
		// mark all notifications as READ
		markAllAsRead(action:String): Observable<any>;
		// get single notification
		getNotification(id: Int): Observable<Notification>;
		// get All notification
		getAllNotifications(): Observable<Notification[]>;
	}



```



<br/>


