# 1. Value Proposition

## Core Value Proposition
SeneParking transforms the parking experience at Universidad de los Andes through an intelligent, data-driven platform that eliminates parking uncertainty and streamlines the entire parking process. The app combines real-time availability tracking, smart access systems, and predictive analytics to save users time and reduce stress, while generating valuable data insights for better parking management.

SeneParking's value proposition rests on three foundational pillars: technological innovation, user-centric design, and data intelligence. Our implemented features create immediate value through convenience and efficiency, while our business intelligence capabilities enable continuous improvement. The sustainable revenue model ensures long-term viability while maintaining accessibility, making SeneParking a comprehensive solution for campus parking management that benefits all stakeholders in the university ecosystem.

### 1. Implemented Features Supporting the Value Proposition

The heart of SeneParking's value lies in its smart parking management system. Our IoT-based real-time parking spot detection works seamlessly with automated license plate recognition to create a frictionless parking experience. The interactive map interface provides users with instant visibility of available spots, including specialized filtering for electric vehicles, addressing the growing need for EV support on campus.

We've enhanced the user experience through a comprehensive suite of features. Built-in navigation guides users directly to available spots, push notification system keeps users informed about parking availability, and offline support ensures the app remains functional even with intermittent connectivity.

### 2. Data Collection and Business Intelligence Capabilities

The platform's data strategy focuses on collecting and analyzing meaningful patterns that benefit both users and operators. We gather operational data about parking usage patterns and user preferences, transforming this information into actionable insights for capacity planning and resource allocation. Our predictive capabilities leverage this data to forecast demand, optimize pricing strategies, and improve resource allocation. This creates a virtuous cycle where better data leads to improved services, which in turn generates more valuable data.

Our business intelligence framework operates across multiple dimensions to ensure continuous service improvement. We monitor system performance in real-time, tracking response times and system reliability during peak usage periods. This technical monitoring is complemented by deep user behavior analysis, helping us understand how students and faculty interact with different features.

The platform collects and analyzes user patterns to optimize the parking experience. We track feature adoption rates, particularly for new technologies like license plate recognition and spot reservations. This data-driven approach allows us to continuously refine our offerings and introduce features that truly matter to our users.

### 3. Revenue Model Integration

SeneParking's revenue model is designed to be sustainable while providing value to all stakeholders. Our primary revenue streams come from transaction-based fees on parking payments and premium reservations. We've also developed partnership opportunities with nearby parking facilities and local businesses, creating a broader parking network for our users.

The premium features tier will offer advanced capabilities like priority spot access, providing additional value for power users while maintaining essential functionality in the base offering.

## What Value do We Create for Stakeholders?

For users, SeneParking delivers immediate value through time savings and stress reduction. The real-time availability information and guaranteed parking through reservations transform what was once an uncertain process into a smooth, predictable experience.

The university benefits from improved parking resource utilization and valuable data insights for campus planning. The platform's ability to optimize parking usage and generate additional revenue streams provides tangible returns on the technology investment.

Business partners gain access to a targeted university demographic and valuable integration opportunities. The data insights we provide help partners make informed decisions about services and promotions.


# 2. Micro-Optimization Strategies
## a. Initial Performance Evaluation

**Scenario steps:**

1. Open the app and log in.
2. Search for a parking lot.
3. Make a reservation and select payment.

Our objective is to conduct a performance evaluation before implementing micro-optimizations. Based on the results, we will propose targeted micro-optimization strategies and perform a subsequent round of testing to assess their impact.

We are utilizing the Xcode Instruments tool to measure key performance metrics, including overdrawing, CPU usage, GPU performance, and memory management efficiency.

### Pre-Micro Optimization Analysis of SeneParking

![image](https://github.com/user-attachments/assets/3194ab26-5418-4ff1-99e5-a52a4634e3e7)

1. CPU Utilization:

High usage on the main thread dominated by operations such as dyld3::MachOFile (dynamic linking) and strcmp (string comparisons).
Dynamic linker overhead suggests inefficiencies in loading frameworks and resolving dependencies during runtime.

2. Memory Allocations:

Significant transient memory usage (~2.7 GB) indicates heavy reliance on temporary memory for operations like animations and image processing.
Persistent memory (~155 MB) is within reasonable limits, but high transient allocation may impact low-memory devices.

3. Leaks and GPU:

No memory leaks detected, confirming effective use of ARC.
No GPU usage recorded, implying that rendering tasks may be CPU-bound, potentially impacting performance in animation-heavy interfaces.

4. Performance Bottlenecks:

The app's initialization and runtime operations are slowed by dependency resolution and frequent string operations.
Animation-related processes (Core Animation) contribute to transient memory usage, which could be optimized.


## b. Strategies' Design and Justification

**String Handling Optimization:**

**Design**

- Replace Raw Strings with Enums: Use enums instead of raw strings for states (e.g., reserved, available) to enable efficient comparisons.

- Cache or Precompute Results: Store results of frequent string comparisons or use hashed values to reduce redundant operations.

- Dictionary-Based Logic: Replace multiple conditional checks with dictionary lookups for faster and cleaner code.

**Justification**

Why: Profiling revealed excessive strcmp calls causing CPU inefficiencies.

Impact: Reduces runtime CPU usage on the main thread, improving responsiveness.

Safety: Non-disruptive changes that maintain existing functionality while enhancing code readability and scalability.

**Example**

Before:

`if parkingState == "reserved" { handleReservation() }`

After:

`enum ParkingState: String { case reserved, available }`

`let actions: [ParkingState: () -> Void] = [.reserved: handleReservation]`

`if let state = ParkingState(rawValue: parkingState) { actions[state]?() }`

**Conclusion**: This optimization is a high-impact improvement for SeneParking.

## c. Post-Optimization Performance Evaluation

**Overall Scenario Duration:**

Pre-Optimization Duration: The scenario took significant time to complete due to heavy string comparisons, redundant network calls, and inefficient memory usage.

Post-Optimization Duration: The scenario was almost twice as fast post-optimization. The improved performance is primarily due to reduced CPU usage (from string handling optimizations), faster network calls (by caching availability), and more efficient memory management.

<img width="872" alt="image" src="https://github.com/user-attachments/assets/fb4c935b-c200-4d09-895d-1e0aef4386ca">

1. CPU Utilization:

After applying the optimizations, CPU usage on the main thread has significantly decreased. The removal of raw string comparisons, replaced by enums, reduced the reliance on strcmp and other string-handling operations, leading to faster execution. Background threading for network requests further reduced CPU strain on the main thread, improving app responsiveness.

2. Memory Allocations:

Transient memory usage has been notably reduced, with a decrease in temporary memory allocations, particularly during network operations and UI updates. Caching availability results and offloading tasks to background threads helped reduce peak memory usage. Persistent memory usage remains stable, indicating improved memory management without introducing new issues.

3. Leaks and GPU:

No memory leaks were detected, confirming continued effective use of ARC. While GPU usage was still not explicitly recorded, the optimization of CPU-bound tasks, especially for UI rendering and animations, likely allowed the system to leverage GPU resources more effectively, resulting in smoother animations and transitions.

4. Performance Bottlenecks:

The main performance bottlenecks related to dynamic linking and string operations were effectively addressed. With string operations optimized via enums and heavy tasks offloaded to background threads, the app now performs faster with lower initialization times and smoother UI transitions, reducing the impact of animation-related memory spikes.

**Conclusion**:
Post-optimization, SeneParking performs significantly better with reduced CPU usage, optimized memory management, and faster overall processing. The improvements were especially evident in network tasks, UI responsiveness, and animation smoothness, contributing to a better user experience.

# 3. Final List of Implemented Features
## a. Sprint 2:
- *esta*
- *esta*
- *y esta*

## b. Sprint 3:
- *esta*
- *esta*
- *y esta*

## c. Sprint 4:
- Cancel Reservation [multi-threading/concurrency strategy]
- Manage a Parking Lot [local storage strategy by saving Parking Lot id]
- **Payments**: The SeneParking payment system provides a streamlined process for users to pay for their parking reservations. The feature supports multiple payment methods including credit/debit cards and digital payment platforms (Nequi and Daviplata), with real-time validation and clear feedback. Users can view their payment summary, including duration and total amount, before confirming their transaction. The interface guides users through the payment process with intuitive form progression and clear error messages, ensuring a smooth experience from reservation to payment completion.
  - **Caching Strategy**:
The feature implements a lightweight caching system using UserDefaults, storing only non-sensitive payment information to enhance user experience while maintaining security. The system caches the last four digits of previously used cards, cardholder names, and a payment history log (limited to the last 10 transactions). This approach allows returning users to quickly select previous payment methods while still requiring secure information (CVV, expiry date) for each transaction. The caching strategy was chosen for its simplicity, built-in persistence, and minimal storage footprint, perfectly suiting the app's needs without compromising security or user privacy.
- *Note:* Every feature has Eventual Connectivity (ECn) strategies related to it. For the first feature, X does Y. For the second feature, X does Y. For the third feature, X does Y.

# 4. Final List of Implemented Views
## a. Sprint 2:
- *esta*
- *esta*
- *y esta*

## b. Sprint 3:
- *esta*
- *esta*
- *y esta*

## c. Sprint 4:
- **My Reservations**:
- **Payments**: Handles the final step of the parking reservation process. It appears after a successful spot reservation and consists of three main sections: a payment summary card displaying reservation details and total amount, a payment method selector with support for cards and digital payments, and a dynamic form that adapts based on the selected payment method. When using card payments, the view presents a form with real-time formatting and validation for card number, expiration date, and CVV, along with the option to save card information for future use. The view maintains the app's existing design language, using consistent colors, spacing, and feedback mechanisms, while adding specific UI elements for payment processing such as loading states during transaction processing and success/failure alerts. Navigation is handled automatically, with the view appearing after reservation confirmation and returning to the main map upon successful payment.
- **Parking Lot Manager**: (2 views: log into an existing Parking Lot and Manage the Parking Lot)

# 5. Final List of Implemented Business Questions
## a. Sprint 2:
- Type 1:

    What is the average response time for real-time parking spot availability updates, and does it exceed our target of 1 second?

- Type 2:

    Do we have information on the cheapest spots to park?
    Yes, then we can recommend a user park on one of those spots.

    Do we have real-time information on the user’s location?
    Yes, then we can recommend a user park on one of those nearby spots.

    Do we have information on what parking lots have spots available for EV use?
    Yes, then we can recommend an EV user park on one of those spots.

    What percentage of users activate the in-app navigation feature when approaching the campus parking areas?
    Greater than 75%, then we can recommend the routes for the in-app navigation based on the insight on traffic gathered from other users’ phones.

    On average, what parking payment option is used the most by the users of the app?
    Parking payment option XXXX, then we can arrange the parking payment option list to give more visibility to option XXXX.

- Type 3:

    Which parking-related feature (spot reservation, real-time availability, or navigation assistance) is used most frequently by our users on a weekly basis?

    What percentage of users have clicked on the license plate recognition beta feature for automated entry?

    Is the usage frequency of parking spots in the Santodomingo building through our app exceeding the parking lot's capacity? Consequently, should we expand to nearby independent parking lots?

- Type 4:

    We are a business that collects real-time position data about our users. What are the geographical locations within the city where many students go through at a given time while commuting?
    Those locations are X, Y, and Z, then we can sell this information to marketing agencies that are interested in advertising products to students.

- Type 5:

    How does the implementation of our real-time spot detection system impact both the app's performance metrics (such as server response time and data accuracy) and user behavior patterns (like frequency of app usage and time spent searching for parking)?

## b. Sprint 3:
- How can we improve both user satisfaction and parking space utilization by implementing a real-time reservation system that processes multiple validations concurrently?
- How can the app improve user satisfaction and optimize parking space usage by implementing a real-time, concurrent reservation system with validations that ensure availability and prevent double-booking?

## c. Sprint 4:
- *esta*
- *esta*
- *y esta*

# 6. Ethics Video

[Link to our video](https://www.youtube.com/watch?v=SPrpR8TRyUQ)