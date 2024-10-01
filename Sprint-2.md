# Architecture structure

## Architecture pattern

### MVVM (Clean Architecture)

**What is clean architecture?**
 
Clean Architecture is a widely adopted architectural pattern in software engineering, designed to organize code in a way that separates different concerns into distinct layers. It aims to structure software systems with a strong focus on maintainability, flexibility, and independence from external factors like frameworks or databases.

At the core of Clean Architecture is the concept of organizing code into concentric circles, with the innermost circles containing the business logic and domain objects, free from any dependencies on external systems. This separation allows the core logic to remain unaffected by changes in the outer layers, such as user interfaces, infrastructure, or databases. In other words, the business logic stands at the center, and any specific technologies or frameworks are kept on the outer circles, ensuring that the core of the application remains stable and adaptable.

One of the key benefits of Clean Architecture is the flexibility it provides in terms of technology. You can delay decisions about which frameworks, databases, or other tools to use until later in the development process, allowing you to focus on building the essential business rules and policies first. The outer layers, which handle the implementation details like the user interface or database access, are then built to support these core policies.

Clean Architecture divides a system into two major components: policies and details. The policies refer to the business rules and procedures that guide the system's behavior, while the details refer to the specific implementations needed to carry out these policies, such as database interactions or user interface code.

![Clean Architecture](https://github.com/user-attachments/assets/d5cc8268-3d4b-4dd6-86bd-f0578eb4f127)

The structure is presented in the next diagram:

![0_soTOxWqpTFqriWKQ](https://github.com/user-attachments/assets/59872590-825e-491c-bce8-2b1d4f0b770c)

The SustainU app’s architecture is designed to be scalable, maintainable, and testable, with a clear separation of concerns. The MVVM pattern ensures that the UI logic is separated from business logic, while Clean Architecture guarantees modularity and ease of extension. The chosen technologies, such as Firebase and Google Maps API, enable efficient real-time data handling and location services, providing a seamless user experience in encouraging sustainable recycling habits on campus.

**Architectural Layers**

1. Presentation Layer (UI/Widgets)
This is the UI layer of the app, where the user interacts with Flutter widgets. The presentation layer includes both the visual components and the logic responsible for managing the UI state.

Views: These are the UI components that display information to the user and send user interactions to the ViewModel.

* sing_in_view: Handles user authentication using Auth0.
* map(view): Shows correct recycling practices.
* greenpoints(view): Displays nearby recycling points.
* verification_vew: Shows user profile information and recycling history.
* State Management (ViewModel): This layer is responsible for managing the state of each view. It listens to user input, performs business logic (via the domain layer), and updates the view accordingly. In MVVM, each ViewModel is connected to a specific View.

Each ViewModel performs specific tasks relevant to the corresponding view and interacts with the domain layer to fetch and manipulate data.

2. Domain Layer
The domain layer is responsible for implementing business logic and use cases for the app. This layer is independent of any specific framework, meaning it does not depend on the UI or data layers.

Use Cases: Each use case represents a specific action or function that the app performs. Use cases are typically implemented as classes that interact with repositories and manage core business rules.

* AuthenticateUser: Manages user login and authentication through Auth0.
* RecyclingPoints: Fetches location data from the repository using the Google Maps API.


3. Data Layer
This layer is responsible for accessing and managing the data. It includes repositories that abstract data operations and interact with APIs, local databases, or remote services.

Repositories: Repositories handle data retrieval and management, acting as an abstraction between the domain layer and the data sources. Each repository is responsible for interacting with a specific data source or API.


* AuthRepository: Manages user authentication and session data via Auth0.
* RecyclingRepository: Retrieves recycling data and classification from APIs.
* MapRepository: Fetches locations of nearby recycling points using the Google Maps/Apple Maps API.
* Data Sources: Each repository can interact with different data sources, such as:

* * Firebase (Cloud Firestore): For user data and image storage.
* * Google Cloud/Firebase Storage: For storing user data, logs, and images.
* * Google Maps API: For fetching and displaying recycling points.

The repository pattern decouples the business logic from the data access logic, making the app easier to maintain and scale. Each repository abstracts data access and provides a single source of truth for the app, allowing for easier modification (e.g., replacing Firebase with a different backend).

This can be seen when it separates the UI (View) from the business logic (ViewModel). This can be seen in the way models, services, and UI components are structured in the lib directory.

**Rationale for the organization:**

* Separation of Concerns: By structuring the project into different layers (core, data, domain, and presentation), each layer is responsible for a specific function (e.g., UI in the presentation layer, business logic in the domain layer). This makes the app easier to maintain, scale, and test.

* MVVM and Clean Architecture: This structure aligns with the MVVM pattern, where each ViewModel is responsible for the logic of its corresponding view, and the domain layer handles the use cases that encapsulate business logic. Clean architecture principles are followed by separating the domain, data, and presentation layers.

* Modularity and Reusability: Organizing reusable components such as widgets into their own folder encourages modularity. Additionally, separating services and repositories makes it easier to update and manage data sources or APIs in the future.

![Folder image organization architecture](https://github.com/user-attachments/assets/9e1a75eb-41da-4b06-90ff-c6252d2378c1)


### Design Patterns

**Builder Pattern:** It is used for the UI components built and configured in Flutter (such as using Padding, Text, and Column widgets). This resembles the builder pattern, where various components such as the mentioned before are added step by step.

**Factory Method:** The _buildGridButton() method acts like a factory, encapsulating the creation of grid buttons. Each button is created with a different label and icon, but the process of creation is unified.

```dart
Widget _buildGridButton(String label, IconData icon, Color color) {
  return Card(
    shape: RoundedRectangleBorder(
      borderRadius: BorderRadius.circular(16),
    ),
    child: InkWell(
      onTap: () {},
      child: Padding(
        padding: const EdgeInsets.all(16.0),
        child: Row(
          children: [
            Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              children: [
                Icon(icon, color: color, size: 40),
                SizedBox(height: 10),
                Text(label, style: TextStyle(fontFamily: 'Montserrat')),
              ],
            ),
          ],
        ),
      ),
    ),
  );
}
```

**Command Pattern:** The use of onPressed callbacks in buttons like in the SplashScreen class demonstrates the Command Pattern, where pressing a button triggers a command (navigating to another screen).

```dart
ElevatedButton(
  onPressed: () {
    Navigator.pushNamed(context, '/sign_in');
  },
  child: Text('Sign In', style: TextStyle(color: Colors.white)),
  style: ElevatedButton.styleFrom(backgroundColor: Color(0xFFB1CC33), minimumSize: Size(200, 50)),
);
```

### Tactics

**Future Handling:** In the Map view, the use of Future<void> for asynchronous operations such as fetching location updates, reflects a common tactic in Flutter for handling asynchronous tasks.

**Separation of Concerns:** This tactic divides different responsibilities into distinct modules. For example, the HomeScreen focuses on the UI, while the widgets like HeaderWidget and BottomNavBar are separated into their own files to handle specific tasks.

```dart 
import '../widgets/head.dart';
import '../widgets/bottom_navbar.dart';
```

**Data Validation:** This tactic ensures that user inputs are correctly processed, improving system reliability. In the SignInScreen, validation for text input ensures data correctness.

```dart 
TextFormField(
  validator: (value) {
    if (value.isEmpty) {
      return 'Please enter your username';
    }
  },
)
```

## Components diagram

## Deployment diagram

## Class Diagram