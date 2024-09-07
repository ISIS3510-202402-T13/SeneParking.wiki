Sprint 1 marks the beginning of our project, where we focus on laying the groundwork for the tasks ahead. During this sprint, the team will concentrate on understanding the project scope, setting up the necessary tools, and planning the initial phases of development. Key objectives include defining the project requirements, outlining the architecture, and starting the initial implementation.

For detailed documentation and deliverables, please refer to the following item list:

* [MS2: Deliverable](https://github.com/ISIS3510-202402-T13/SeneParking/wiki/MS2)

* [MS3: Deliverable](https://github.com/ISIS3510-202402-T13/SeneParking/wiki/MS3)

* [MS4: Deliverable](https://github.com/ISIS3510-202402-T13/SeneParking/wiki/MS4)

# Deliverable Sprint 1: Solution context and design

## Problem and value proposition



## Problem-Alternative-Solution structure

### PAS Diagram 1
**Problem**: Users do not have access to real-time information about parking lot availability near Universidad de los Andes, causing frustration and time loss.

**Alternative**: Look for signs that display availability or communicate that the parking lot is full.

**Solutions**:

* _Sensors and Cameras_: Utilize existing infrastructure to provide real-time availability, improving user experience.
* _Integration with payment/registration system_: A more economical but less precise option, suited for parking lots without sensors or cameras.

### PAS Diagram 2
**Problem**: Users feel anxious and frustrated because they cannot estimate the wait time in the parking queue.

**Alternative**: Use personal judgment based on traffic and lines to estimate the wait time.

**Solutions**:

* _Location and traffic data_: Provides real-time estimates, improving user planning but requires constant data access.
* _User manual input_: Involves active user participation, similar to Waze, but could lead to inaccuracies.
* _Predictive analysis_: Relies on historical data, with accuracy improving as more user data is provided.

### PAS Diagram 3
**Problem**: Users are frustrated by the inability to make advance parking reservations, leading to uncertainty and stress.

**Alternative**: Offer reservations based on schedules or pay for monthly subscriptions.

**Solutions**:

* _Online reservation system_: Flexible and user-friendly but risks overbooking.
* _Reservations based on schedules_: Reduces peak demand but is less flexible and changes each semester.
* _Reservations for priority groups_: Ensures availability for key users, providing peace of mind for essential personnel.

### PAS Diagram 4
**Problem**: University users cannot easily access historical data on parking usage, leading to inefficiencies in planning parking.

**Alternative**: Ask peers or rely on memory to identify high-demand parking spots.

**Solutions**:

* _Historical database_: Allows for detailed usage analysis but requires a robust storage system.
* _Weekly reports_: Provides a general overview of parking occupancy, easy to implement but less interactive.
* _Interactive graphs_: More engaging and user-friendly but requires more complex development.

### PAS Diagram 5
**Problem**: Users are stressed when no parking is available, as they lack information on alternative parking options nearby.

**Alternative**: Talk to peers or staff for guidance on alternative parking locations.

**Solutions**:

* _Information on alternative parking lots_: Provides immediate solutions by listing nearby parking options, though these may be less convenient in terms of distance.

### PAS Diagram 6
**Problem**: Users are frustrated because they do not receive real-time notifications about changes in parking availability, causing missed opportunities.

**Alternative**: Users must manually monitor parking queues or rely on physical signs.

**Solutions**:

* _Push notifications_: Quick and efficient but may become overwhelming if too frequent.
* _Email alerts_: Suitable for less frequent users but not ideal for urgent updates.

### PAS Diagram 7
**Problem**: Users have difficulty finding the exact location of an available parking space, leading to confusion and wasted time.

**Alternative**: Rely on parking staff or physical signage to navigate the parking lot.

**Solutions**:

* _Digital signage_: User-friendly for all but dependent on physical infrastructure.
* _Interactive maps_: Intuitive and helps navigation but depends on real-time data accuracy.
* _Numbered parking spaces_: Simple to implement and improves navigation, though effectiveness may vary by parking lot layout.

### PAS Diagram 8
**Problem**: Users are unaware of parking rates and payment methods before entering, which can lead to surprise costs and frustration.

**Alternative**: Check signs at the parking lot entrance, though these may be outdated or hard to read.

**Solutions**:

* _Payment in the app_: Convenient for users but requires trust in digital payments.
* _Display rates and payment methods_: Ensures transparency by providing accessible and up-to-date information for all parking lots nearby.

## Context canvas



## Persona descriptions



## Empathy maps

### Overall Description for All Empathy Maps

These empathy maps represent the key user groups at Los Andes University, revealing their unique parking-related challenges. Together, they provide essential insights for developing a user-centered ParkingApp that meets the diverse needs of students, faculty (university staff), visitors, and individuals with disabilities.

### Empathy Map: Felipe (Student)

**Description**: Felipe is a 21-year-old undergraduate student at Los Andes University, balancing a busy schedule of classes and extracurricular activities. His main frustration stems from the daily struggle to find parking on time, adding unnecessary stress to his academic commitments. His goal is to find a reliable and efficient parking solution that allows him to focus on his studies without worrying about parking availability.

[Empathy Map Student](https://1drv.ms/i/s!ArGoqBOEYY1snqo6B2brCEzVzrC3Zg?e=XKDe9l)

### Empathy Map: Professor Sandra (Faculty Member)

**Description**: Sandra is a 45-year-old professor at Los Andes University, juggling teaching, research, administrative duties and professional career. Time is a critical resource for her, and the current inefficient parking system often causes delays in her tight schedule. Her priority is to reduce stress through timely and accurate parking information, ensuring that she can arrive at her lectures and meetings on time.

[Empathy Map Professor](https://1drv.ms/i/s!ArGoqBOEYY1snqo8sFsE1GK0f_W5RQ?e=HamwwR)

### Empathy Map: Lewis (Visitor)

**Description**: Lewis, a 35-year-old visitor attending a conference at Los Andes University, experiences anxiety due to his unfamiliarity with the campus layout, particularly the parking facilities. As a first-time visitor, he values clear guidance on parking availability and accessible routes, ensuring he can find his way without stress or delay.

[Empathy Map Visitor](https://1drv.ms/i/s!ArGoqBOEYY1snqo7ksmU9KeQdK3T_A?e=jEt6LQ)

### Empathy Map: Carlos (Wheelchair User)

**Description**: Carlos, a 28-year-old wheelchair user, frequently visits Los Andes University for academic and social purposes. His primary concern is the accessibility of parking spaces and campus navigation, as current facilities often lack clear information on accessible routes. Carlos needs a solution that prioritizes accessibility, allowing him to move freely and comfortably throughout the campus.

[Empathy Map Person with Disability](https://1drv.ms/i/s!ArGoqBOEYY1snqo9l0KXeF_cCSq2UQ?e=Xfnb8r)

## Business questions



## VD Map



## Functional scenarios



## Quality scenarios
### First quality scenario
| Scenario name                             | User attempts to find a parking spot without granting location access.            |
|-------------------------------------------|-----------------------------------------------------------------------------------|
| Quality attributes involved in the scenario | Usability                                                                         |
| App status and context                    | The app is launched, and the user is on the main screen where they can search for parking spots. The app is designed to use the phone's GPS to suggest nearby parking spots. |
| Changes in the context (includes what the persona is doing) | The user attempts to find a parking spot by selecting the "Find Parking Near Me" option, but they have not granted the app permission to access their phone’s location. |
| System reaction to the changes in the context | The app detects the lack of location access and prompts the user with a message indicating that location services are disabled. It provides two options: 1. **Enable Location Services:** Redirects the user to the device settings to enable location access for the app. 2. **Manual Location Entry:** Allows the user to manually enter a location (e.g., city, street) to search for parking spots near that specified location. |



