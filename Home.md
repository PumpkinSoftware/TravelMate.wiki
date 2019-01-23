Welcome to the TravelMate wiki!

Here you can find additional development information about our app.
#
### INFRASTRUCTURE
  TravelMate architecture consists of a set of microservices that communicate with each other 
  through APIs using HTTP protocol and JSON messages.  
  In the Back-End side, we have a Node-JS server
  and we choosed as database Mongo-DB. During the development phases, we decided to use the Docker platform for 
  testing and debugging; when the application is almost finished, we will use a Cloud platform able to run 
  our microservices.  
  For the Front-End we choosed the Android platform, so, we are developing our app with Android-Studio in 
  Java.   
  An important external service that we will use is Firebase, especially regarding the authentication part of the user. 
  Lastly, about security, we will implement an HTTPS server to protect our messages via SSL and we will use a node-js 
  module called Helmet to prevent “man-in-the-middle” attacks with counterfeit certificates (you can see a clear paint on 
  the slides of [first milestone](https://docs.google.com/presentation/d/1V3NEngYWi-IVNm8uyA-6jAlhKxV82ZXCWahTvfVvlZM/edit?usp=sharing)).
#
### PROGRESS
  During this first part of development, we made a google survey focused on the 
  problems of traveling and on their possible solutions.
  Based on the answers, we thought about the features to be included in our app and we divided the work of the 
  team. Then we made a second survey based on ui mockups and scenares that a user could choose, finally, we started to 
  code essential parts of our app.
  
#
### FEATURES LIST
  
  1. Ability to organize and plan a trip in all its aspects, all on one platform. | Estimated time: Front-End 7 
     days, Back-End 5 hours;
  2. Ability to share the travel plan with other users, that can join in to it and then travel with them. | Estimated Time: 3 days;
  3. Trips search function with filters. | Estimated time: 6 hours;
  4. Log-In system and user profiles. | Estimated time: Front-End 2 hours, Back-End 5 hours.
  5. User review system. | Estimated time: 7 days;
#
### ROAD MAP
  Over the next month, ahead of Milestone 2, we will work to implement the client / server interaction 
  through the main APIs using the APK sketch of the app and the server / database infrastructure that we already 
  have.  
  We will create APIs that can store data user accounts and trips created on the database.  
  We will add user profiles, so, users could log into TravelMate.  
  Moreover, we will implement the trip creation by a user.  
  Other APIs will help us to complete the travel search function.  
  We will also improve the graphic implementation of the android application.  
  Within Milestone 3 we will implement the user reviews system and a public beta along with other features and 
  fixes if needed.


 



