Sprint 2 marks the transition from conceptualization to actualization in our project development process. During this sprint, our team will focus on bringing our ideas to life through user interface design and initial coding. We'll start by translating our design thinking outcomes into a visually appealing and functional UI, ensuring it aligns with user needs and project goals. Subsequently, we'll dive into the development phase, building our product backlog and implementing core features. Throughout this process, we'll apply the architectural concepts, design principles, and patterns discussed in class, laying a solid foundation for our application. This sprint represents a crucial step in transforming our vision into a tangible product, setting the stage for further refinement and feature development in subsequent sprints.

For detailed documentation and deliverables, please refer to the following item list:

* [MS6: Deliverable](https://github.com/ISIS3510-202402-T13/SeneParking/wiki/MS6)
* [MS7: Deliverable](https://github.com/ISIS3510-202402-T13/SeneParking/wiki/MS7)

# Business Questions

## Type 1:
1. **What is the average response time for real-time parking spot availability updates, and does it exceed our target of 1 second?**

## Type 2:
2. **Do we have information on the cheapest spots to park?**  
   Yes, then we can recommend a user park on one of those spots.

3. **Do we have information on what parking lots have spots available for EV use?**  
   Yes, then we can recommend an EV user park on one of those spots.

4. **What percentage of users activate the in-app navigation feature when approaching the campus parking areas?**  
   Greater than 75%, then we can recommend the routes for the in-app navigation based on the insight on traffic gathered from other users’ phones.

5. **On average, what parking payment option is used the most by the users of the app?**  
   Parking payment option XXXX, then we can arrange the parking payment option list to give more visibility to option XXXX.

## Type 3:
6. **Which parking-related feature (spot reservation, real-time availability, or navigation assistance) is used most frequently by our users on a weekly basis?**

7. **What percentage of users have clicked on the license plate recognition beta feature for automated entry?**

8. **Is the usage frequency of parking spots in the Santodomingo building through our app exceeding the parking lot's capacity? Consequently, should we expand to nearby independent parking lots?**

## Type 4:
9. **We are a business that collects real-time position data about our users. What are the geographical locations within the city where many students go through at a given time while commuting?**  
   Those locations are X, Y, and Z, then we can sell this information to marketing agencies that are interested in advertising products to students.

## Type 5:
10. **How does the implementation of our real-time spot detection system impact both the app's performance metrics (such as server response time and data accuracy) and user behavior patterns (like frequency of app usage and time spent searching for parking)?**

# Analytics Pipeline

![DataPipeline drawio](https://github.com/user-attachments/assets/db6f2c4c-8de6-481e-bb6d-6bb6e246ee38)

Above is the defined Data Pipeline for the project. Each of the layers shown were chosen based on the specifications of the app being built, our familiarity with each technology, and how well we thought they worked with each other.

For the data source, we are opting for a structured relational database, using MySQL / Firebase, depending on the availability. Given the information the app is going to handle (parking sports, routes, user profiles, etc.), we concluded that a relational database would be the easiest to manage and work with.

For the integration layer we opted for API Rest, which will communicate with our storage layer to save data to SQL Databases. As mentioned before, this choice was made primarily due to the type of data the app is going to interact with. Additionally, given the data source identified, it made sense that the data was stored in a similar way.

In the processing layer, we decided to use self hosted scripts that will handle the data being received and output the expected results. For this sprint, we identified two main functionalities, namely, the filtering and identification of parking spot given certain parameters, and the calculation of fees after someone has finished using a parking spot, given their circumstances.

Lastly, in the presentation layer, we have decide to employ software like Power BI and Tableu, to facilitate data analysis should the need present itself. The choice of these technologies was made due to the familiarity we share with said resources and because they allow for both simple and complex data views.

# Architectural Design

## Architecture Definition

![layered-architecture](https://github.com/user-attachments/assets/5e10d863-764a-4da6-b0c4-757dabd07f4f)

## Class-Entity Diagram

![image](https://github.com/user-attachments/assets/55c1c29b-1730-430f-b5d0-3c3dc568a5c5)

This class-entity diagram represents the core structure of the SeneParking app, designed to streamline parking management at Universidad de los Andes. The diagram illustrates the key entities and their relationships within the system.

The User class is central, connecting to Vehicle, ParkingHistory, Reservation, Payment, and Notification classes. This structure allows for comprehensive user management, including vehicle registration, parking activities tracking, and communication. The ParkingLot and ParkingSpot classes represent the physical parking infrastructure, with attributes that enable real-time availability tracking and special parking designations, such as EV charging.
Reservation and Payment classes handle the booking and financial aspects of the system, ensuring smooth transactions and accurate record-keeping.

This structure supports the app's core functionalities, including real-time parking spot detection, smart access, and in-app payments, while also allowing for future expansions such as integration with nearby parking lots. The relationships between classes represent the real-world interactions between these entities, ensuring a scalable system architecture for SeneParking.

# Implemented Features
