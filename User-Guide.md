# STIMS User Guide 

## Authentication
### Login

By default, visiting the STIMS page will direct you to the login screen if not signed in. Here, you can log in to your account or navigate to the registration page if you haven't signed up for an account yet.

![image](https://github.com/user-attachments/assets/56bba382-4e4f-4496-9cbc-c4c9f79bfd6c)

### Register

The registration page allows you to make your own user account for the STIMS web app. All fields are required--username and email must be unique. After successful registration, you will be redirected to the login page.

![image](https://github.com/user-attachments/assets/784b1e6d-ba27-454b-8998-8ad25329e163)


## Pages 

### Page Navigation 

In order to traverse between the pages of the STIMS web application, users can click on the hamburger menu located in the top left corner of the page at any time to open the side navigation bar. 

![image](https://github.com/user-attachments/assets/5adc2374-327b-4131-b532-b2cb89da051c)

### Dashboard 
The dashboard is the main landing page of the STIMS web application. Here, you can see all items that are stored in the catalog, split up by item type. To search the catalog, simply start typing in the input box at the bottom of the page. Additional filtering options are available by clicking the filter icon next to the search input bar, such as hiding unavailable items from the catalog view.

![image](https://github.com/user-attachments/assets/747f1149-5f3b-40a8-98c6-1e57c725b3b9)

### Item View 
Clicking an item on the Dashboard will bring up Item View. In Item View, you can see more details about the item that you've selected, including related images or tags. At the bottom of the popup is a button that allows you to check out the item if it is available. Please note that if an item is checked out or unavailable, you may still view the information of the item, but you will not be permitted to check out the item.

![image](https://github.com/user-attachments/assets/ffc8b3ca-8fcb-45a9-a515-2e618ddd0b01)


### Profile 
Your profile can be accessed from both the sidebar navigation menu or by clicking the profile icon in the title bar. Here, you can see information about your user, including any permissions/roles that you have been assigned, which will appear under your name and username. Below your user information is a table consisting of all of the items that you have checked out. If you'd like to return an item, you can select the "Return Item" button. This makes the item available for checkout again through the catalog. 

![image](https://github.com/user-attachments/assets/c7ae58bc-6516-40a0-91de-a64447c8d793)

### Intake
Intake is a special page accessible to users with the "Cataloger" role. On this page, a user may add an item to the catalog by first choosing the type of item that they'd like to add and then filling in the required details depending on the item type. Once the item is added, it will appear in the catalog view and will be available for checkout (by default). 

![image](https://github.com/user-attachments/assets/d9777c1a-01e7-4fb9-89e9-7c4733d31471)

### Administration

Administration is a special page accessible to users with the "Administrator" role. On this page, several functions and options are available for use by database administrators only. In addition to these is the Role Management function, in which Administrators are able to assign user roles to other users, such as "Cataloger". More functions and system customization will be available here soon.

![image](https://github.com/user-attachments/assets/5fcd564a-ff76-4829-8218-4737f3d2446e)


## Frequently Asked Questions (FAQ)

### Q: How do I check out an item from the catalog?
A: Checking out an item from the catalog is easy. On the Dashboard, you are presented with all items that are present in the catalog. After locating the item that you want (either manually or by searching/filtering), click the item to open the Item View. From there, if the item is available and not currently checked out, you are presented with the option of checking out the item. Once checked out, you can navigate to your User Profile and verify that the item is checked out. Currently, there is not a limit to how many items a user can check out at a time.

### Q: What happens if I lose or damage an item I checked out?

A: If you lose or damage an item you’ve checked out, you should report it to a database administrator as soon as possible. Administrators have special tools to mark the item as lost or damaged, which will update its status in the catalog and make it unavailable for future checkouts. This helps maintain the accuracy of the inventory and ensures other users know the item is no longer accessible.

### Q: How do I add a new item to the catalog?

A: To add a new item to the catalog, you must have the Cataloger role. If you have this role, you can access the Intake page from the side navigation menu. On the Intake page, you’ll select the type of item you want to add and fill in the required details (e.g., name, description, tags, etc.). Once the item is added, it will appear in the catalog and be available for checkout by default. If you don’t have the Cataloger role, you’ll need to contact an administrator to request it.

### Q: Can I see a history of items I’ve checked out in the past?

A: Currently, STIMS does not support viewing a history of items you’ve checked out in the past. You can only see the items you currently have checked out on your Profile page.

### Q: What should I do if I forget my password or can’t log in?

A: If you forget your password or are unable to log in, you’ll need to contact a database administrator for assistance. Administrators can reset your password and provide you with temporary login credentials. Unfortunately, there is no self-service password reset option at this time.