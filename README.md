# Smart Kitchen

Smart Kitchen is a Human-Computer Interaction (HCI) project that combines a physical kitchen setup with a digital cooking assistant.

The project uses TUIO markers, Bluetooth, gesture recognition, gaze tracking, computer vision, and an AR component to allow users to interact with the system in different ways.

## About the Project

The main idea is to make the cooking process more interactive.

Instead of using only a keyboard and mouse, the user can place physical markers representing ingredients and kitchen tools. The system detects these markers and uses their position and rotation to control different parts of the application.

The system can also identify different users and load their preferences, allowing cooking suggestions and the interface to change depending on the active profile.

## Main Features

- TUIO-based tangible interaction
- Physical ingredient and kitchen-tool markers
- Marker rotation for quantity interaction
- Personalized user profiles
- Bluetooth-based user identification
- Face recognition and profile registration
- Recipe and meal suggestions
- Calorie and health information
- Gesture recognition
- Gaze tracking
- Gaze analytics and summary reporting
- Circular menu
- Contextual CRUD operations
- Computer vision and object detection
- Unity-based AR functionality
- Chef and client profiles

## Technologies Used

- C#
- Python
- TUIO
- reacTIVision
- YOLOv8
- Computer Vision
- Bluetooth
- Socket Programming
- Unity
- Augmented Reality
- Visual Studio

## Application Preview

### Login Interface

The Smart Kitchen access panel presents multiple interaction methods, including TUIO markers, face recognition, and Bluetooth-based user identification.

The interface also displays system status, profile registration instructions, marker controls, and Bluetooth connection status.

![Smart Kitchen Login Interface](./login-interface.png)

### Gaze Analytics and Summary Report

The system generates a gaze summary report containing interaction statistics collected during a user session.

The report includes:

- Session duration
- Gaze hits across screen regions
- Hit percentage for each region
- Focus duration
- Total valid gaze hits
- Most frequently observed screen region

![Gaze Summary Report](./gaze-summary-report.png)

The report demonstrates session-level gaze analytics and reporting. The displayed values describe a recorded interaction session rather than the accuracy of the gaze tracking model.

## TUIO Interaction

TUIO is used to detect and track physical fiducial markers.

The C# application receives TUIO events and uses the marker position, rotation, and session information to control the application.

The project includes the TUIO C# library and the related demo applications.

The main application is implemented in `TuioDemo.cs`.

## Kitchen Markers

The following marker IDs are used by the Smart Kitchen application:

| Marker ID | Object |
|-----------:|--------|
| 0 | Chicken |
| 1 | Tomato |
| 2 | Onion |
| 3 | Spices |
| 4 | Rice |
| 5 | Oil |
| 6 | Spoon |
| 7 | Pot |
| 8 | Knife |

The rotation of some markers can also be used as an input for changing quantities.

## User Profiles

The application supports user profiles containing information such as:

- Favorite meals
- Favorite recipes
- Disliked ingredients
- Blocked ingredient markers
- Accent theme
- Welcome message
- User role
- Cooking preferences

The profile configuration is stored in:

`SmartKitchenProfiles.txt`

Only anonymized or demonstration profile data should be included in the public repository.

## Bluetooth

Bluetooth is used as one of the ways to identify the active user.

After a user is identified, the application can load the corresponding profile and use the stored preferences when displaying meals and recipes.

Bluetooth functionality is implemented through the Python components included in the project.

## Gesture Recognition

The project includes a Python-based gesture recognition component.

Gestures can be used as an additional way of interacting with the Smart Kitchen application without relying only on physical markers or a mouse.

The gesture component communicates with the main application using a local socket connection.

## Gaze Tracking

Gaze tracking is another input method included in the project.

The gaze component communicates with the C# application through a local socket and can be used to track where the user is looking during interaction.

The system also supports collecting gaze-related information and generating session summaries for interaction analysis.

## Circular Menu

Marker `20` is used for the circular menu.

The menu provides access to different functions of the Smart Kitchen application through tangible interaction.

## Login and Profiles

Marker `25` can be used for login and profile interaction.

The system can load a user's profile and use the stored information to personalize the interface and cooking suggestions.

The login interface also presents face recognition and Bluetooth-based profile identification.

## CRUD Operations

The project includes contextual CRUD functionality.

Different marker IDs can be used for operations related to creating, reading, updating, and deleting information within the application.

The CRUD markers are:

- Marker 11
- Marker 12
- Marker 13
- Marker 14

## Computer Vision

The project contains computer vision components written in Python.

A YOLO model is included in the project and is used by the camera and object detection component of the system.

The computer vision components are kept separate from the main C# application and communicate with it when required.

## Augmented Reality

The project includes a Unity-based AR component.

Marker `30` is used to trigger the AR functionality.

The AR component is included as an additional way of presenting information during the cooking interaction.

## Heatmap

Marker `50` is associated with the heatmap functionality.

The heatmap can be used to visualize gaze or interaction-related information collected by the system.

## Communication

Some of the system components communicate through local sockets.

| Component | Port |
|-----------|------|
| Gesture communication | 5000 |
| Gaze communication | 5001 |

The Python components and the C# application use these connections to exchange information during runtime.

## Project Structure

The main files and folders include:

```text
smart-kitchen/
│
├── TUIO/
├── OSC.NET/
├── PyBluez-0.23/
├── people/
│
├── SmartKitchenProfiles.txt
├── TUIO_CSHARP.sln
│
├── TUIO_DEMO.csproj
├── TUIO_DUMP.csproj
├── TUIO_LIB.csproj
│
├── TuioDemo.cs
├── TuioDemoObject.cs
├── TuioDump.cs
│
├── gesture_control.py
├── Bleak Bluetooth.py
├── bluetooth_profile_scanner_socket_professional.py
│
├── login-interface.png
├── gaze-summary-report.png
│
├── app.config
├── LICENSE.txt
├── README.md
└── README.txt
```

## Learning Objectives

This project was developed to explore practical concepts in Human-Computer Interaction and intelligent interactive systems, including:

- Multimodal interaction
- Tangible User Interfaces (TUI)
- Computer vision and object detection
- Gesture-based interaction
- Gaze tracking and interaction analytics
- Personalized user experiences
- Bluetooth-based identification
- Python and C# integration
- Socket-based communication
- Augmented Reality

## Limitations and Privacy

Smart Kitchen is an academic HCI prototype rather than a production-ready cooking assistant.

Some functionalities depend on external hardware, camera availability, Bluetooth connectivity, and the configuration of individual software components.

User identification, face recognition, and gaze tracking components require further evaluation before use in real-world environments.

Personal information, facial recognition data, Bluetooth device identifiers, and private user profiles should not be published without appropriate authorization.

The application screenshots and session reports demonstrate selected system outputs but do not constitute comprehensive performance or accuracy testing.

## License

See [LICENSE.txt](./LICENSE.txt) for license information.
