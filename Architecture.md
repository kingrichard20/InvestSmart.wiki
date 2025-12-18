## Purpose
This section details the overall structure of the InvestSmart app, including how frontend and backend components interact to deliver a seamless user experience.

## Architecture Diagram
<img width="784" height="1168" alt="image" src="https://github.com/user-attachments/assets/1a4e6e36-096e-4c25-81a6-b2f55e4d37f9" />

## Frontend Architecture
The frontend is built using Flutter and FlutterFlow, enabling responsive UIs across iOS and Android. Key components include:
* Screens: Home, Lessons, Quizzes, Simulator, Profile.
* Libraries: Provider for state management, http for Cloud/API calls, charts_flutter for visualizing portfolio data.
* Structure: Modular widgets for reusability, with FlutterFlow handling visual design and code generation.

## Backend Architecture
* The backend leverages Firebase for scalability:
* Server: Serverless via Cloud Functions, handling API requests to external services like AlphaVantage.
* Database: Firestore for storing user data, lessons, quizzes, and simulated portfolios.
* Third-Party Services: AlphaVantage for market data feeds; Firebase Authentication for user management.

The app follows a client-server model where the mobile client communicates securely with Firebase services.