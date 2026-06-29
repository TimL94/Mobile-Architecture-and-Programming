# Weight Tracker Mobile App

## Project Overview

The Weight Tracker app is a mobile application developed for CS-360 Mobile Architect & Programming. The app was designed to help users record daily weight entries, set a goal weight, and track their progress over time. The final project demonstrates mobile app design, user-centered interface planning, SQLite database storage, and functional Android app development.

## Briefly summarize the requirements and goals of the app you developed. What user needs was this app designed to address?

The goal of the Weight Tracker app was to create a simple mobile application that allows users to track their weight over time. The app needed to support account creation, user login, daily weight entry, goal weight tracking, and data storage. The app was designed for users who want a straightforward way to monitor weight progress without needing a larger fitness or nutrition app.

The main user need this app addresses is organization. Users need a quick way to save weight records, view previous entries, update incorrect entries, delete records, and compare their current weight to a goal weight. The app also includes an optional SMS notification feature for goal weight alerts.

## What screens and features were necessary to support user needs and produce a user-centered UI for the app? How did your UI designs keep users in mind? Why were your designs successful?

The app required several screens to support the user flow. These included a login screen, an SMS permission screen, a weight log screen, and an add/update weight screen. The login screen allows users to create an account or log in. The SMS permission screen explains that notifications are optional. The weight log screen displays the goal weight and saved weight entries. The add/update screen allows users to enter a date and weight or edit an existing record.

The UI was designed to keep each screen focused on one main task. This helped make the app easier to understand and use. Button labels were clear, the layout was simple, and the app used consistent colors across screens. The weight log table made it easy for users to see their saved records and quickly choose whether to edit or delete an entry. These designs were successful because they supported the main user needs without adding unnecessary complexity.

## How did you approach the process of coding your app? What techniques or strategies did you use? How could those techniques or strategies be applied in the future?

I approached the coding process in stages. First, I focused on creating the XML layouts for the main screens. Then I added the Java code needed to connect the buttons, navigation, and user actions. After that, I added the SQLite database using a `DatabaseHelper` class. This helped separate the database logic from the main activity logic and made the code easier to manage.

I used a step-by-step development strategy. I built one feature at a time, tested it, and then moved to the next feature. For example, I worked on login and account creation before moving on to the weight log, CRUD functionality, goal weight feature, SMS permission handling, and date validation. This strategy can be applied in future projects because it makes larger applications easier to build and debug. It also helps prevent too many problems from being introduced at once.

## How did you test to ensure your code was functional? Why is this process important, and what did it reveal?

I tested the app by running it in Android Studio and checking each major user flow. I created an account, logged in, continued through the SMS permission screen, set a goal weight, added a weight entry, edited the entry, deleted the entry, and logged out. I also tested the date validation by entering an incorrect date format to make sure the app rejected it.

Testing was important because it confirmed that the app worked as intended and that the screens were connected correctly. It also helped reveal small issues that needed improvement, such as needing a logout button, making the SMS screen automatically continue after a permission choice, and validating the date format before saving a record. Testing showed that the app met the main functional requirements and handled user input more reliably.

## Consider the full app design and development process from initial planning to finalization. Where did you have to innovate to overcome a challenge?

One challenge was connecting the original UI design to working app functionality. In Project Two, the app screens were mainly visual designs. In Project Three, those screens had to become functional. I had to make sure the XML IDs matched the Java code, that each button performed the correct action, and that the database stored and returned the correct information.

Another area where I had to adjust was the SMS permission flow. The app needed to request SMS permission, but it also needed to continue working if the user denied permission. To solve this, I made the SMS permission screen optional and allowed the app to automatically continue to the weight log after the user either allowed or denied SMS access. This made the app more user-friendly and supported the requirement that SMS permission should not block app functionality.

## In what specific component of your mobile app were you particularly successful in demonstrating your knowledge, skills, and experience?

I was particularly successful with the CRUD functionality and database integration. The app allows users to create, read, update, and delete weight records using SQLite. This showed my ability to connect the user interface to stored data and build a working app flow.

I was also successful in applying my existing development experience to a mobile environment. I already build full stack web apps in the MERN stack that are meant to work on both phones and computers, so I was familiar with designing user flows, connecting interfaces to data, and testing features. This project helped me apply those same skills in Android Studio using Java, XML layouts, SQLite, and mobile-specific permission handling.
