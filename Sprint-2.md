<div align="center">
  <img src="https://github.com/user-attachments/assets/a86f06de-727b-4a93-83be-21ee35cbeee3" width="400" />
</div>

# Architectural  design  (AD)

## Flutter (Dart)

### MVVM with Clean Architecture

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

```dart
Column(
  children: [
    const Padding(
      padding: EdgeInsets.all(8.0),
        child: Column(
          children: [
            Icon(Icons.keyboard_arrow_up, color: Colors.green),
              Text(
                "Find collection points near you",
                style: TextStyle(
                  fontSize: 20,
                  fontWeight: FontWeight.bold,
                  color: Colors.black),
                ),
           ],
       ),
   ),

```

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

**Facade:** The ChatService class acts as a facade to the underlying complexities of interacting with the chat API. It abstracts the details of how the requests are made, how responses are processed, and how different configurations or parameters may need to be set.

```dart
String trashString = trashTypes.map((e) => e.type).join(', ');
  openaiAnswer = await ChatService().request("Answer for the image: Which of these types of trash is the user taking the picture holding?: $trashString. Answer only with the type", imageBase64);
  appropriateBin = "Couldn't find an appropriate bin for this item";
  for (TrashTypeIcon trash in trashTypes) {
    if (openaiAnswer!.contains(trash.type)) {
      foundTrashType = trash.type;
      openaiAnswer = await ChatService().request("Answer for the image: What is the most appropriate bin to dispose of a $foundTrashType in?. Indicate if none of the present bins are appropriate", imageBase64);
      appropriateBin = openaiAnswer!;
      break; // Exit loop after the first match
    }
  }
```

### Tactics

**Future Handling:** In the Map view, the use of Future<void> for asynchronous operations such as fetching location updates, reflects a common tactic in Flutter for handling asynchronous tasks. Such as the making customMarkers in the map.

```dart
 Future<void> customMarker() async {
    BitmapDescriptor.asset(
      const ImageConfiguration(),
      "assets/ic_pick.png",
      width: 40,
      height: 40,
    ).then((icon) {
      setState(() {
        customIcon = icon;
        setMarkers();
      });
    });
  }
```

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
**Error Handling:** The code includes error handling in the request method of ChatService, as well as in the FutureBuilder to manage API failures gracefully. This ensures that the application can respond appropriately to errors without crashing.

```dart 
try {
      Message message = Message(
        role: "user",
          content: [
            {"type": "text", "text": prompt},
            {
              "type": "image_url",
              "image_url": {"url": "data:image/png;base64,$photoBase64"},
            },
          ],
        );

      ChatRequest request = ChatRequest(maxTokens: 50, messages: [message]);
      if (prompt.isEmpty) {
        return null;
      }
      http.Response response = await http.post(
        chatUri,
        headers: headers,
        body: request.toJson(),
      );
      if (response.statusCode == 200) {
        var responseBody = jsonDecode(response.body);
        var result = responseBody['choices'][0]['message']['content'];
        return result;
      } else {
        return null;
      }
    } catch (e) {
      print("an error was found: $e");
    }
```

### Class (widget) Diagram

[Flutter_Diagram(svg)](https://github.com/ISIS3510-Team14/Data/blob/master/Flutter_Diagram.svg)

![Flutter_Diagram(svg)](https://github.com/user-attachments/assets/d830bc4f-ae03-49ee-82f6-8bda1ef4bc7f)

### Components Diagram
![component drawio](https://github.com/user-attachments/assets/b26e9a57-61e4-42c5-a764-e9740c19d9d6)
In this diagram the different components that make up the application are listed and connected to understand the flow and relationships. In first place we have the Authentication interface that integrates with Auth0 for secure user login and management. The GreenPoints interface connects with Google Maps to provide users with real-time information about nearby recycling points. The Scan interface interacts with ChatGPT to assist users by offering educational guidance on the correct recycling bin. Additionally, the ScoreBoard interface handles app’s gamification features, tracking user progress. On the backend, the DataBase includes both GCP and Firebase, which store user data, recycling information, and other real-time data necessary for the app’s functioning.

### Deployment Diagram
![sustainU-Deployment](https://github.com/user-attachments/assets/ed523101-0eea-4796-95ea-4de1aed6d3b1)

This diagram provides a clear overview of the SustainU app's deployment architecture. It shows that the Android app communicates with the fastAPI backend, which, in turn, interacts with the PostgreSQL database. Each block has specific roles, ensuring the app runs efficiently for users interested in recycling, with core features such as user management, point tracking, recycling information, and location-based services.