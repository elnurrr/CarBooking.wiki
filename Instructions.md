In this repository you can find the source code for "Car Booking" client-side solutions written for SharePoint 2010, 2013 and Online. The solutions can be used to create other types of booking as well.

Upon installation the final result is going to be something like this...

![carbooking](https://github.com/elnurrr/CarBooking/blob/master/Images/carbooking.png)


The installation involves some "manual labor" but nothing difficult.

1. Copy list templates (.stp files) from "List Templates" folder to your site collection's "List Template Gallery"

![listtemplategallery](https://github.com/elnurrr/CarBooking/blob/master/Images/listtemplategallery.png)

2. Create "CarBooking", "CarBooking_Resources", "CarBooking_Permissions" and "Notifications" apps (lists) from respective templates. If you prefer other names for these apps (lists), pay attention to step 8

![apps](https://github.com/elnurrr/CarBooking/blob/master/Images/apps.png)

3. Copy "Scripts" folder along with its subfolders and files to your subsite's "Site Assets" folder

![siteassets](https://github.com/elnurrr/CarBooking/blob/master/Images/siteassets.png)

4. Add "Content Editor" web part to "CarBooking" list and link it to "carbooking.htm" file

5. Add the following workflow to "Notifications" list

![workflow](https://github.com/elnurrr/CarBooking/blob/master/Images/workflow.png)

6. Give users "Contribute" permissions for "CarBooking" and "Notifications" lists

7. Update "CarBooking_Resources" and "CarBooking_Permissions" lists contents according to your requirements

8. If you used other names for above mentioned four apps (lists), open "carbooking.js" file in an editor and update lines from 15 to 18 with REST names of your apps (lists)

![script](https://github.com/elnurrr/CarBooking/blob/master/Images/script.png)