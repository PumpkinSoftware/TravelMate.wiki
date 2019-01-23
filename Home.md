Welcome to the TravelMate wiki!

This is the summary of our work.

- INFRASTRUCTURE: TravelMate architecture consists of a set of microservices that communicate with each other 
  through APIs with HTTP protocol and JSON messages. In the Back-End part we have the server written in Node-JS 
  and the chosen database is Mongo-DB. During the development phases we decided to use the Docker platform for   
  testing and debugging and, when the application is nearly finished, we will use a Cloud platform able to run 
  our microservices. For the Front-End we chose the Android platform, developing our app with Android-Studio in 
  Java. 
  An important external service used is Firebase, especially the Authentication part. Lastly, on the security 
  side, we will implement an HTTPS server to protect our messages via SSL and use a node-js module called Helmet 
  to prevent “man-in-the-middle” attacks with counterfeit certificates (you can see a clear paint on the slides 
  of first milestone).

- PROGRESS: During this first part of development we initially made a survey on google survey focused on the 
  problems of travel in general and on their possible solutions.
  Based on the answers we thought about the features to be included in our app and we divided the work of the 
  team.

- FEATURE LIST: The main features are:
  1. Ability to organize and plan a trip in all its aspects, all on one platform. | Estimated time: Front-End 7 
     days, Back-End 5 hours;
  2. Ability to share the travel plan with other users and travel with them. | Estimated Time: 3 days;
  3. User review system. Estimated time: 7 days;
  4. Trips search function with filters. | Estimated time: 6 hours;
  5. Log-In system and user profiles. | Estimated time: Front-End 2 hours, Back-End 5 hours.

- ROAD MAP: Over the next month, ahead of Milestone 2, we will work to implement the client / server interaction 
  through the main APIs using the APK sketch of the app and the server / database infrastructure we already 
  have.
  We will create APIs that can store data user accounts and trips created on the database. You can create your 
  own user profile and log into TravelMate, you can also organize a trip or join one of them. Other APIs will 
  help us to complete the travel search function.
  We will improve the graphic implementation of the android application.
  Within Milestone 3 we will implement the user reviews system and a public beta along with other features and 
  fixes if needed.


 



