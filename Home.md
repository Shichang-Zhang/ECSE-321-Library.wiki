Welcome to Group 18 Library System User Manual!

# Menu
* [Initialization(For adminstrator)](https://github.com/McGill-ECSE321-Fall2021/project-group-18/wiki/User-Manual#initializationfor-adminstrator)
* [How to run the frontend (for tester)](https://github.com/McGill-ECSE321-Fall2021/project-group-18/wiki/Web-User-Document#how-to-run-the-frontend-directlyfor-tester)
* [Home Page](https://github.com/McGill-ECSE321-Fall2021/project-group-18/wiki/User-Manual#homepage)
* [User](https://github.com/McGill-ECSE321-Fall2021/project-group-18/wiki/User-Manual#user)
* [Librarian](https://github.com/McGill-ECSE321-Fall2021/project-group-18/wiki/User-Manual#librarian)

# Web Frontend Webiste

PS: Since the server in heroku sometimes stays at hibernate mode, it might takes a long time to open. It is usual that it occurs error when opening for the first time. Besides, since the app is deployed on the Heroku, the librarian system time will be the Heroku time (different from Montreal time zone). Please make sure that when you run the app, the system time of your device is after the Heroku time (you can adjust your device system to be in the "tomorrow") because we don't allow the operations such as register an event in the past time. 

[Web Backend Website](https://library-backend-d24.herokuapp.com/)

[Web Frontend Website](https://library-frontend-d13.herokuapp.com/)



# **Initialization(Important!)(For adminstrator)**


Before using the system, the adminstrator of this library should initialize the system by following command:
`http://(backend url)/init`

For example:

`http://localhost:8080/init` (For Local)
`https://library-backend-d24.herokuapp.com/init` (For Web)

After initializing, you will see the following information in your window:

![success](https://github.com/McGill-ECSE321-Fall2021/project-group-18/blob/main/UML%20class%20diagram/321%20User%20Manual/init1.PNG?raw=true)

If the window shows "Fail", the system has already been initialized.


***


Then get the default head librarian account by the command:

`http://(backend url)/librarians/librarianList`

The website will show the id of the head librarian account:

![lib](https://github.com/McGill-ECSE321-Fall2021/project-group-18/blob/main/UML%20class%20diagram/321%20User%20Manual/init2.PNG?raw=true)

Then you can use the librarian account to create items, events and manage everything in the library, which will be introduced detailed in "Librarian" Part of this manual.

# Homepage
![Home](https://github.com/McGill-ECSE321-Fall2021/project-group-18/blob/main/UML%20class%20diagram/321%20User%20Manual/0_new.PNG?raw=true)

In system homepage, you can choose your user role to enter the system.

# User

For a new user, you can click "Sign Up" Button to create a new account. For an existing user, you can click "Login" to go to your home page.
![1_user_start](https://github.com/McGill-ECSE321-Fall2021/project-group-18/blob/main/UML%20class%20diagram/321%20User%20Manual/1_UserStart_new.PNG?raw=true)


## User Sign Up

### How to run the frontend directly(for tester)

Testers can apply the following format to sign up an account to enter the system:

Name: JunjianChen

Street: McGill

Town: videha(local)

PostCode: H3A1A9

Want to have a online account: Yes

Username: apple1

Password & Confirm Password: Aa123456

email address: c707173012@gmail.com

Then use username "apple1" and password "Aa123456" to login.


***


> You can choose to sign up an offline or an online account. With an offline account, you can still access to the service of library offline, but cannot enjoy our service online. <br>With an onlin e account, you can view all events, items, your item reservations and event registrations after logging in.

By typing in name, address, postcode and choose a town you live in you can create an offline account.

![signup](https://github.com/McGill-ECSE321-Fall2021/project-group-18/blob/main/UML%20class%20diagram/321%20User%20Manual/1.1%20User_SignUp.PNG?raw=true)

![choose town](https://github.com/McGill-ECSE321-Fall2021/project-group-18/blob/main/UML%20class%20diagram/321%20User%20Manual/1.13_User_SignUp_ChooseTown.PNG?raw=true)


To login into the system, you can clicking the switch to create an online account. In additon, an username, a password and an valid email address are needed.

![online](https://github.com/McGill-ECSE321-Fall2021/project-group-18/blob/main/UML%20class%20diagram/321%20User%20Manual/1.12%20User_SignUp_WithOnlineAccount.PNG?raw=true)

After clicking the 'Submit' button, if account is created successfully, a pop-up window will show up which contains your identical user id and your online account username(if you choose to have an online account). 

![signup_done](https://github.com/McGill-ECSE321-Fall2021/project-group-18/blob/main/UML%20class%20diagram/321%20User%20Manual/1.14_User_SignUp_Done.PNG?raw=true)



## User Login

Type in your online account username and password and press the "Login" button to login.

Press the "Reset" button to re-enter your username and password.

If you do not have an account, press the green button "Don't have an online account" to sign up. After clicking you will jump to the sign up page.

![Userlogin](https://github.com/McGill-ECSE321-Fall2021/project-group-18/blob/main/UML%20class%20diagram/321%20User%20Manual/1.2_User_Login.PNG?raw=true)



## User Homepage

After logging in successfully, you will jump to your user homepage to access to our services.

![User Home](https://github.com/McGill-ECSE321-Fall2021/project-group-18/blob/main/UML%20class%20diagram/321%20User%20Manual/1.3.UserHome.PNG?raw=true)

By clicking each square button, you can access to the corresponding service.

### Borrow

In "Borrow" Page, you can view all available items in the library.

It is available to search the items by name or its item category.

![Borrow](https://github.com/McGill-ECSE321-Fall2021/project-group-18/blob/main/UML%20class%20diagram/321%20User%20Manual/1.31_BorrowHome.PNG?raw=true)

 You can also choose an item to directly check out or reserve it for a timeslot.

![reserve](https://github.com/McGill-ECSE321-Fall2021/project-group-18/blob/main/UML%20class%20diagram/321%20User%20Manual/1.32Reserve.png?raw=true)


If successfully borrow/reserve, a pop-up window will show up.

![Success](https://github.com/McGill-ECSE321-Fall2021/project-group-18/blob/main/UML%20class%20diagram/321%20User%20Manual/1.311_BorrowSuccess.PNG?raw=true)

![reserve success](https://github.com/McGill-ECSE321-Fall2021/project-group-18/blob/main/UML%20class%20diagram/321%20User%20Manual/1.312_reserve_success.PNG?raw=true)


### My Item

In "My Item" page, you can view all of your item reservation records.

By choose an item reservation to canel a future item reservation or return an item you have borrowed.

> You cannot cancel an item reservation if the current time has expired the its start time


![my item](https://github.com/McGill-ECSE321-Fall2021/project-group-18/blob/main/UML%20class%20diagram/321%20User%20Manual/1.33_MyItem.PNG?raw=true)

You can also extend your item reservation by click "Renew" button. A new expired date and time is needed to be choose.

![renew choose time](https://github.com/McGill-ECSE321-Fall2021/project-group-18/blob/main/UML%20class%20diagram/321%20User%20Manual/1.35_Renew.PNG?raw=true)


You can also choose to view valid/expired item reservation only.

![Valid/Expired](https://github.com/McGill-ECSE321-Fall2021/project-group-18/blob/main/UML%20class%20diagram/321%20User%20Manual/1.34_ValidorExpired.PNG?raw=true)

### Event

In "Event" page, you can view all events in library.

You can register by choosing it and clicking the "register" button.

![Event](https://github.com/McGill-ECSE321-Fall2021/project-group-18/blob/main/UML%20class%20diagram/321%20User%20Manual/1.36_Event.PNG?raw=true)

### My Event

In "Event" page, you can view all your event registration.

You can unregister an event registration by choosing it and clicking the "unregister" button.

![My evernt](https://github.com/McGill-ECSE321-Fall2021/project-group-18/blob/main/UML%20class%20diagram/321%20User%20Manual/1.37_MyEvent.PNG?raw=true)

If unregister successfully, a pop-up window will show up.

![unregister](https://github.com/McGill-ECSE321-Fall2021/project-group-18/blob/main/UML%20class%20diagram/321%20User%20Manual/1.38_Unregister.PNG?raw=true)

### Update Account

In "Update Account" page, you can view or update your current address, username and email.

By clicking the three blocks in the right part of the window, you can choose the information you want to update.

![updateaddress](https://github.com/McGill-ECSE321-Fall2021/project-group-18/blob/main/UML%20class%20diagram/321%20User%20Manual/1.38_updateaddress.PNG?raw=true)


![2](https://github.com/McGill-ECSE321-Fall2021/project-group-18/blob/main/UML%20class%20diagram/321%20User%20Manual/1.39_updateusername.PNG?raw=true)

![email](https://github.com/McGill-ECSE321-Fall2021/project-group-18/blob/main/UML%20class%20diagram/321%20User%20Manual/1.310_updateemail.PNG?raw=true)

### Exit
By clicking the "Exit" button, you will logout and go to the system home page.

# Librarian
### Librarian login
Librarians only need to input their id to login.

![librarianLogin](https://github.com/McGill-ECSE321-Fall2021/project-group-18/blob/main/UML%20class%20diagram/321%20User%20Manual/Screenshot%202021-11-30%20222026.png)

Normal Librarians can only access Event, Item and User module from their page. The head librarian can access Event, Item, BusinessHour, Employment and User module. Both kinds of librarian have the same functions in the Event, Item and User Module. On any module page, Pressing close button can return to the homepage.

By clicking each square button, librarians can access to the corresponding service.
![head librarian menu](https://github.com/McGill-ECSE321-Fall2021/project-group-18/blob/main/UML%20class%20diagram/321%20User%20Manual/Librarian/Librarian_Homepage.PNG?raw=true)

### User Management
In user management page, all user accounts will be shown here.

By clicking the green button, the page will jump to user sign up page, which is for the scenario that a librarian helps a users to sign up his/her account.

The librarian can also delete a user account. By clicking a row to select a user account, and clicking the "delete" button, it will be deleted.

![User](https://github.com/McGill-ECSE321-Fall2021/project-group-18/blob/main/UML%20class%20diagram/321%20User%20Manual/Librarian/user.PNG?raw=true)

### Event Management
In event page, all events in the library systems will be shown here.

![event](https://github.com/McGill-ECSE321-Fall2021/project-group-18/blob/main/UML%20class%20diagram/321%20User%20Manual/Librarian/Librarian_Event.PNG?raw=true)

To create an event, librarains need to input the name of the event and select a time slot by the date and time picker. Then click the "create event" button.

![date](https://github.com/McGill-ECSE321-Fall2021/project-group-18/blob/main/UML%20class%20diagram/321%20User%20Manual/Librarian/Select_Date.PNG?raw=true)

![time](https://github.com/McGill-ECSE321-Fall2021/project-group-18/blob/main/UML%20class%20diagram/321%20User%20Manual/Librarian/Select_Time.PNG?raw=true)

To update an event, the librarians need to input the id of the event to be updated, and select a new time slot. Then click the "update event time" button.

![Update](https://github.com/McGill-ECSE321-Fall2021/project-group-18/blob/main/UML%20class%20diagram/321%20User%20Manual/Librarian/Update_EventTime.PNG?raw=true)

By clicking the blue "delete" button on the right of information of events, the event on the following row will be deleted.

### Item Management

All items in the library will be shown here. 

![items](https://github.com/McGill-ECSE321-Fall2021/project-group-18/blob/main/UML%20class%20diagram/321%20User%20Manual/Librarian/item.PNG?raw=true)

To create an item, librarians need to input their name, select an item Category for it and click the "create item" button.

![create_item](https://github.com/McGill-ECSE321-Fall2021/project-group-18/blob/main/UML%20class%20diagram/321%20User%20Manual/Librarian/Create_Item.PNG?raw=true)

To update an item, the librarians need to input the id of the item to be updated, and enter a new name.

![new name](https://github.com/McGill-ECSE321-Fall2021/project-group-18/blob/main/UML%20class%20diagram/321%20User%20Manual/Librarian/Update_ItemName.PNG?raw=true)

By clicking the blue "delete" button on the right of information of items, the item on the following row will be deleted.

### Employment Management
Only Head Librarian can access this module. 

The head librarian can hire librarians by entering the name and address of the new librarian and clicking the hire button. A new librarian account will be created.

The head librarian can fire normal librarians by choosing the librarian and clicking fire. the selected librarian account will be deleted.

![assign_bh](https://github.com/McGill-ECSE321-Fall2021/project-group-18/blob/main/UML%20class%20diagram/321%20User%20Manual/Librarian/BH.png?raw=true)

The head librarian can assign business hour to the chose librarian with the businesshour id input and clicking the assign button. (red arrow in the picture)

Unassigning Businesshour requires head Librarian click the unassign button after choosing the librarian. (blue arrow in the picture)

The head librarain can also transfer its head librarian identity by selecting a normal librarain and clicking the "updateHead" button. In this way, the current login head librarian account will become a normal librarian account. The selected librarian account will become a head librarian account. (As shown in the picture below)

![update_ishead](https://github.com/McGill-ECSE321-Fall2021/project-group-18/blob/main/UML%20class%20diagram/321%20User%20Manual/Librarian/updateHead.PNG?raw=true)


### Business Hour Management

This module can only been seen by the Head Librarian. All opening hours(business hours) of the library will be shown here. The library can have at most 7 business hours, each stands for a day of week.

![aef](https://github.com/McGill-ECSE321-Fall2021/project-group-18/blob/main/UML%20class%20diagram/321%20User%20Manual/Librarian/Create_BusinessHourResult.PNG?raw=true)

To create a business hour, the librarian needs to input a day of week index (1-7 stands for Monday to Sunday), select start time and an end time for the business hour and create the "create" button.

Day of week index table:

| Day of Week | Index |
|-------------|-------|
| Monday      | 1     |
| Tuesday     | 2     |
| Wednesday   | 3     |
| Thursday    | 4     |
| Friday      | 5     |
| Saturday    | 6     |
| Sunday      | 7     |

![bh_small](https://github.com/McGill-ECSE321-Fall2021/project-group-18/blob/main/UML%20class%20diagram/321%20User%20Manual/Librarian/Create_Business%20Hour.PNG?raw=true)

The librarian can also update an business hour by clicking a row to select a business hour, selecting new start and end time then clicking the update button.

![UpdateBH](https://github.com/McGill-ECSE321-Fall2021/project-group-18/blob/main/UML%20class%20diagram/321%20User%20Manual/Librarian/StepOfUpdateBH.png?raw=true)

### Exit
By clicking the "Exit" button, you will logout and go to the system home page.









