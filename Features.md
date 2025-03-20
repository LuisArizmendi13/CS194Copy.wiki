# Features 
This page outlines the features developed throughout the project, highlights remaining tasks, and includes screenshots of our application.

# What We Built In This Phase
## Menu Management System 
* **Feature:** Create, edit, archive, and publish menus dynamically 
* **Implementation:**  
  * **Live Menu** – Displays the active menu currently in use at the restaurant. Owners can edit, update, and export menus dynamically.  
  * **My Menus** – A menu repository where owners can manage past, seasonal, or special event menus, setting one as "Live" when needed.  
    * Includes AI-generated menu creation capabilities.  
  * **Dish Library** – A centralized dish repository where restaurant owners can create, edit, and store individual dishes before adding them to menus.  

## Analytics Dashboard 
* **Feature:** Dashboard that allows restaurant managers to analyze sales trends and make data-driven decisions  
* **Implementation:**  
  * **AI Analytics Assistant** – Users can ask natural language questions such as:  
    * "What are my top-selling items?"  
    * "How can I improve profitability?"  
    * "Which items should I remove from my menu?"  
  * Integrated OpenAI API interprets queries and provides data-backed insights.  
  * **Customizable Data Visualizations** – Users can toggle charts on/off to reduce cognitive overload and display only relevant data.  
    * Available visualizations include:  
      * **Best Selling Items**  
      * **Revenue vs Profit**  
      * **Time of Day Analysis**  
      * **Day of Week Analysis**  
      * **Weather Performance** *(planned future feature)*  
      * **Seasonal Performance** *(planned future feature)*  
    * Each visualization includes an explanation of how to interpret the data.  

## Archive Page 
* **Feature:** A calendar-based archive that lets restaurant owners view past menus and their performance.  
* **Implementation:**  
  * **Interactive Calendar View** – Users can select specific dates to see which menu was running and review its items and overall performance.  
  * **Recent Menus List** – Displays the most recently archived menus for quick access.  

## Order History Page 
* **Feature:** A page that allows restaurant owners to view past orders.  
* **Implementation:** Displays dish name, quantity, total price, and timestamp for each order; updates automatically with the latest order history.  

# What We Want to Build in the Next Phase
* **POS System Integration** – Move beyond our simulated POS system to integrate with real-world restaurant POS platforms.  
* **Advanced AI-Driven Recommendations** – Expand our AI Assistant to proactively suggest menu changes, pricing optimizations, and seasonal recommendations based on historical trends.  
* **Enhanced Archive Analytics** – Allow restaurant owners to compare past menu performance across multiple timeframes (e.g., "How did last winter’s menu perform compared to this year?").  
* **Inventory & Cost Analysis Integration** – Develop tools to:  
  * Track ingredient availability and pricing using inventory APIs.  
  * Suggest menu adjustments based on supply chain fluctuations.  
* **Customer Behavior Analysis** – Implement customer segmentation features that analyze:  
  * Order patterns by demographics, time of day, and frequency.  
  * Repeat vs. new customer behaviors to improve menu targeting strategies.  
  

# MenuVenue Pro: 

This is the application for our audience: restaurant owners. 

## Sign In/Up page:  
![Screenshot 2025-03-19 004711](https://github.com/user-attachments/assets/805315b6-2f66-4b60-8bac-aac409c0ad83) 
Using AWS Cognito our web application for restaurant owners, we are able to keep track of different individuals restaurant data and secure it. In order to access ones account you will need to sign in, however if you are a first time user you can sign in with the link below. For those who are not signed in this is the first page you will be direct to when accessing the site. Signing in is done by using an email  and your password you made. 

![Screenshot 2025-03-19 004752](https://github.com/user-attachments/assets/8e0f5638-6798-4e6a-842f-519ef99908c9)
In the Sign up page you will enter your email you want to use (you will receive an email to confirm it/ verify your account), a password, and a restaurant ID, basically the restaurant name you want to use.  

## Dashboard Page:  
![Screenshot 2025-03-19 004832](https://github.com/user-attachments/assets/7250afd4-5929-485d-96d4-0d090f08229e) 
After signing in you will be brought to the dashboard page. The bar at the top is the navbar which you will you use to navigate across the website. From the dashboard user can can read about what each page on the navbar does and the general flow of our site. There is also a dashboard widget at the bottom left, while this is currently not tied to your account it provides more links to the pages and should eventually display all the restaurants you have made. At the bottom left there is a QR code which will link to a customer side (Menu Venue) application, scroll down to see more. However the site is currently only complete while running from local host so this will only take you to the website if you are running the second site too. If you use your cell phone you will need to add your IP address to the url. However the link at the bottom will also take you to the site.  

## Menu Page:  
Once you click the menu bar at the navbar you will be direct to the Menu page. Here there are tabs which take you to Live Menu, My Menus, and Dish Library. All Menu, Dish, and order data is stored in AWS DynamoDB tables. Menus in the menu table and Dishes on the dish table in which orders for each dish are stored as well. 

### Live Menu 
![Screenshot 2025-03-19 004907](https://github.com/user-attachments/assets/1356eb65-8d26-4fd0-a372-1987b0a7f77c)   

In live menu you can see what menu you have set to live. A live menu is the menu you have currently set to view and to order from for a client/ customer. The menu displays dishes, and lets you see their prices and ingredients. You can also use the export button to download a pdf version of the page, in case this is useful for the client. (EX: to make paper menus for printing) 

### My Menus 
![Screenshot 2025-03-19 004928](https://github.com/user-attachments/assets/31094406-8bf3-45dc-8c26-1e6ac6e66dd1) 
To make menus and view all the menus you have made navigate to My Menus! Here you can see all that and also modify, edit, or deleate any of your menus.  

![Screenshot 2025-03-19 004957](https://github.com/user-attachments/assets/865c5e7a-4331-42c3-bc08-456825f4471d) 
You can also by using the Set Live button change which menu is set to live in this case we changed our live menu from AI 18 to Hello. TO actually make a menu click the Blue + New Menu Button (or AI Generate which we will discuss later) 

![Screenshot 2025-03-19 005049](https://github.com/user-attachments/assets/1ed74e94-7a53-4824-ab85-c0862504773e)  
In the image above we can see the inputs needed to make a new menu. When selecting pages you will be brought to the popup below.

![Screenshot 2025-03-19 005108](https://github.com/user-attachments/assets/0a887353-17f1-4081-aa3c-58606f034bff)  
Here use the buttons to cancel r scroll through your dishes, viewing their ingredients, and selecting the dishes you want to add to your menu. Once you are complete push Update Selection, leave the popup and save menu. Now when you return to a refreshed My Menus you will see the new menu! 

![Screenshot 2025-03-19 005020](https://github.com/user-attachments/assets/dc5196be-17b6-4209-8370-b86cb35e3027) 
Lets check out our newly set to live Menu!  

### AI Generate Button 
An alternative method to make a menu is to use the AI Generate button instead. The idea of this is to use a photo or pdf of a preexisting menu and use the power of AI to make the menu for you. No need to go through the tedious process of making it yourself. TO use it click this salmon colored button. Then the pop up below will appear. 

![Screenshot 2025-03-19 221425](https://github.com/user-attachments/assets/7930c827-10ce-45b3-b9a2-aadaf2eda580)  
Enter your menu's name and give it a file like an image or pdf. Be warned that this feature can potentially fail if text is not clear or cluttered in the file or if AI we utilize fails. Once you complete filling out this, click upload (or cancel if you no longer want to continue).

![Screenshot 2025-03-19 221504](https://github.com/user-attachments/assets/d50d9022-7f71-4768-b4af-d141bbb2c772)  

Here is a side by side of an example using this function with the pdf in question to the right notice the menu names, description, and prices, this feature will parse through it. Click Upload when ready.

![Screenshot 2025-03-19 221532](https://github.com/user-attachments/assets/6e3c47bc-cc42-4546-80c4-7a8ba7f3da4d)  
Once uploaded a uploading ... will appear to signify its being processed. On the right shows messages coming from our backend which is handling API calls. It confirms it received the fake menu(1).pdf and then that it is being sent to AWS Texttract. This AWS feature will extract raw text, before we send this text to an OpenAI (ChatGPT) API so that it can parse through it. Since menus can range in format, noise (from blurriness, other pictures, and details we dont track), and labeling (it may not always be clear what a description vs title is) we use LLMs to gove us flexibility to reason through what every piece of text is, whether its a price, description, ect.  

![Screenshot 2025-03-19 221550](https://github.com/user-attachments/assets/0cc6e627-1bdd-4842-a536-f06cdb58bc39) 
The call to the LLM returns a json with relevant menu data like name, description, and price. Once its done our Uploading ... will change to a Done Processing ... . We can now close this pop up. We should have an AI made menu now in our menus page after refreshing.

![Screenshot 2025-03-19 221625](https://github.com/user-attachments/assets/53605c7a-2b94-4ce1-9738-f60b6189551a) 
The image above shows the newly added AI 192, lets edit it to see details. This is the same edit page and button for all menus whether AI generated or not, functionally speaking. Data will differ based on user input.  

![Screenshot 2025-03-19 221648](https://github.com/user-attachments/assets/d7027c9e-95ce-4d47-a111-836b477719f9) 
The image above shows some of what we where able to extract and the options to edit, update dishes, and delete the menu. 

### Dishes Library 
Clicking to the Dishes Library Page you will be shown all the dishes you have. There are also associated buttons to edit them, delete them, and links to drop down the ingredients per dish.
![Screenshot 2025-03-19 224211](https://github.com/user-attachments/assets/16e97e48-483a-45a7-9045-2f1110277063) 
To make a new dish click the green + New Dish button. Adding new dishes will not only add them here but will let you add this new dish to your menus as shown before with existing dishes.
![Screenshot 2025-03-19 224239](https://github.com/user-attachments/assets/af239582-fe4f-4c9c-9ffd-32dc15431a82)
After clicking the new dish button you will be prompted this pop up to enter details about your dish. There is also a drop down to select existing ingredients from but you can also add nee ones. There are cancel buttons and save dish button. 

## Analytics Page:   
To give our users a way to make informed decision on how and what to change about their menus we have this page to display analytics about their menu performance. Note: this page uses mock up data to show what a restaurant that has had data collected for a while would look like. Eventually we will have this integrated with only a restaurants actual sales data, slowly growing after sales.  
 
![Screenshot 2025-03-19 221247](https://github.com/user-attachments/assets/1ce0cadb-a46d-4f6c-831d-b8e532d04e6d)  
The image above shows the what the page looks like at first glance (scroll down the real site to see all metrics and graphs we will focus on one in this documentation) Lets start off by entering a question into our AI assistant to get a rundown on our data. This assistant allows one to ask an AI (powered by a chatgpt API, fed the data that the analytics page draws from) a question about the data, in case one wants a quick summary, answer about their data, or finds charts to cumbersome. 

![Screenshot 2025-03-19 221226](https://github.com/user-attachments/assets/01ebe146-cf04-4e27-a93e-be205afb2cf5)  
After asking and giving it a few seconds to load you will be given a response! Lets check out a graph.

![Screenshot 2025-03-19 221309](https://github.com/user-attachments/assets/0192634a-3443-411e-b04c-9376759347b5)
Here is an example of one graph showing best selling items. It also includes a box below showing a helpful description of what the data is showing. Remember we have many more graphs as you scroll through the page.

## Archive Page: 
The archive page is made to show users a calendar view of all the dishes they made and set live on a given day. This way they can document what they have done in the past. Furthermore it could be useful in bringing back seasonal menus. 
![Screenshot 2025-03-19 221334](https://github.com/user-attachments/assets/a840bb94-ac86-4f25-8ff0-2ef12e52122d)  
In this page you will see information boxes with further details on the page, and a calendar to see the menus you made. The calendar has buttons to navigate month to month. Click on a day to see details about it, like the menu items on that day as shown below.

![Screenshot 2025-03-19 221354](https://github.com/user-attachments/assets/14786466-2d04-4b59-8312-5f960a614c10) 

This page given it has not been used by restaurants yet has not been integrated with the existing tables and draws on mock data only. It is missing features like bringing back menus and viewing full details and comparing it with current menus. Further development of the features available on this page is necessary. 

## Orders Page  

The orders page shows all the orders coming in from customers entered in the Menu Venue web app. 
![Screenshot 2025-03-19 005235](https://github.com/user-attachments/assets/588484ab-06ff-446e-b1d6-533f656d7f32)  

## To sign out
Click Sign out from the profile picture to sign out. We still need to add functionality to view your profile and view your settings. 

![Screenshot 2025-03-19 233240](https://github.com/user-attachments/assets/3e9d47ff-16b1-4037-ab89-85f1cf045fa7)


# Menu Venue: 

This is the application for our audience's clients (separate web app then Menu Venue Pro): customers. This application allows people to find and order from a restaurant, it is not blocked by a sign in page. It primary serves as a demonstration of how a POS can be integrated with our application. Ideally in the future our users can use alternatives like Toast or square (or even this if they like, but if they have preexisting tools it may be easier to not change). Also this would be powered with payment software either created or something like stripe. 

## Order 

![Screenshot 2025-03-19 005147](https://github.com/user-attachments/assets/f2cc311c-adf4-4f1e-9976-27d648ba976e) 
When first accessing this application a customer will be given this page without the Menu. First they will search by name the restaurant they want to buy from. After it will appear and they will see the menu. They can enter how much of every dish they want and click the green place order button to make the order. 

## Order Summary 
After ordering they will be prompted with a summary of their order. This order will be reflected in the orders page in Menu Venue Pro, while also being added to sales data stored in dynamoDB tables

![Screenshot 2025-03-19 005214](https://github.com/user-attachments/assets/6216953c-8cd9-4425-9fc9-b967adf2ad00) 
