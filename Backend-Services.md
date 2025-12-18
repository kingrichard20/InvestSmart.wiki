## Purpose
Details configuration of integrated Firebase and other services.

## Authentication
Uses Firebase Authentication with email/password and Google sign-in. Custom rules: Email verification required for simulator access. Integrated via Firebase SDK in Flutter.

## Cloud Functions
* Overview: Serverless functions in Node.js for API proxies and data processing.
* Triggers: HTTPS for on-demand calls (e.g., fetchStockData), Firestore on-write for updates.
* Code: Stored in /functions directory; example: index.js with AlphaVantage integration.
* Code Documentation: JSDoc in source files.
* Deployment: Via Firebase CLI: firebase deploy --only functions.

## Database Security
Firestore security rules defined in firestore.rules file:

Allow read/write if authenticated and userId matches.
Example: allow read, write: if request.auth != null && request.auth.uid == resource.data.userId; 

Set via Firebase console or CLI.

## Metrics/Analytics
Firebase Analytics tracks events like screen views, button clicks. Custom parameters for quiz scores. Data viewed in Firebase dashboard.

## A/B Testing 
Using Firebase A/B Testing: Testing UI variants for lesson layouts, metrics: engagement time and completion rate.

## Remote Configuration
Firebase Remote Config controls features like limiting username length or API calls. Updated via console for A/B tests or hotfixes.

## Other Services
AlphaVantage Integration: Via Cloud Functions for rate limiting and secret manager for key security.