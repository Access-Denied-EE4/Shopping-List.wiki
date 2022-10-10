
### **The Client Needs**


The client wants us to create a shopping list web app. When creating an account the user should be able to verify their email address. There should be a navigation bar at the bottom of the app showing icons such as My List, Shop, and Profile. In the shopping part of the app there should be a list of categories that then takes the user to items. The user should be able to add or remove items from their list and track their spending. There should be a feature to keep track of current household products and information about them such as expiry dates. There should be a feature to add items to the list on a regular basis (for eg add milk every second day).

### **An overview of the proposed system**


Our shopping list system will firstly allow you to log in and out of your account from different devices. If you are a new user you will be able to sign up and create an account. Upon doing this you will receive an email verification which you will have to accept. Thereafter you will be greeted with a screen that shows the various different categories of items by the relevant icons. There will be a search bar for you to manually search any items. By clicking each category you will be able to view the many items available for you to add to your list. This is merely browsing the items. You will have to click the ‘+’ icon in order to add/create a new shopping list. You will be able to name it and thereafter begin adding items to the list one by one. Thereafter you can click save and it will save on your profile in the app and be dated with your location. There will also be a navigation bar whereby you can view your profile and all the lists you have created. You will be able to click each list view it, edit it, and delete it. Upon viewing these lists, the amount you will be spending will be visible in order to track your spending. You will be able to enter a budget of much you want to spend. These lists can be shared by clicking a share button when the list is clicked on. By visiting your profile you can change your personal details as well.


### **Non-Functional Requirements**

**Usability**: The application should be easy to use and flow from one page/screen to the next. There should not be much of a learning curve to this application.

**Security**: Only the admin should be able to access everything on the app including the database and other settings/information specifically about the app. The user data will not be shared with any third party.


**Reliability**: The application should be bug-free and any switching between screens should not be glitchy or too time-consuming. Everything should be a smooth process.


**Performance**: The application should respond to any requests (clicks) made by the user instantly. When many users are using the application the system should not fail.

### **User stories and User Acceptance Tests **

1. Add a new item to the list (Web App) 
* User Story: As a user, I am able to add an item to a list in order to develop my digital shopping list on the web application. 
* Size Points: 4
* UAT: Given that I am a user when I see an item I need to purchase, then I can click it and “add to list”.

2. Remove an item from the list (Web App)
* User Story: As a user, I am able to remove an item from a list in order to develop my digital shopping list on the web application. 
* Size Points: 4
* UAT: Given that I am a user when I do not need an item anymore, then I can remove it from my list/cart.

3. View Categories Page (Mobile App) 
* User Story: As a user, after signing in I will be welcomed into the mobile application, to a categories page in order to easily find the items I need.
* Size Points: 4
* UAT: Given that I am a user when I sign in, I will be welcomed with a categories page, then I can easily find the items I need.

4. View Products (Mobile App)
* User Story: As a user, I will be able to view the various products in the categories in order to see what is available to add to my list on the mobile application.
* Size Points: 4 
* UAT: Given that I am a user when I see an item I want to purchase, then I can click “add to list”.
  
5. Email Verification (Mobile Application)
* User Story: As a user, I will receive an email to verify my account when I register to create an account successfully on the mobile application.
* Size Points: 4 
* UAT: Given that I am a user when I sign up for a new account on the application using my email address, then I will receive an email verification for the sign-up.

6. Navigation Bar
* User Story: As a user, I will be able to use a navigation bar in order to switch pages on the app.
* Size Points: 5
* UAT: Given that I am a user when I click an icon on the navigation bar, then I can switch to a different page.
