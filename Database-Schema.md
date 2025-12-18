## Purpose
This outlines the Firestore database structure, ensuring data is organized efficiently for user progress, content, and simulations.
Database Diagram

## Collections and Documents
* user_account (collection): Top-level collection storing user profiles and progress. Each document ID is the user's Firebase Authentication UID.
* holdings (subcollection): Nested under each user_account document. Stores the user's simulated portfolio holdings.
* transactions (subcollection): Nested under each user_account document. Records all buy/sell actions in the portfolio simulator.
* feedback (collection): Top-level collection for user feedback submissions. Document IDs are auto-generated.

## Fields and Data Types
### User Account Collection:
* email: string
* displayName: string
* uid: string
* created_time: timestamp
* photo_url: string
* chapter1_is_completed: Boolean
* chapter2_is_completed: Boolean
* chapter3_is_completed: Boolean
* chapter4_is_completed: Boolean
* chapter5_is_completed: Boolean
* phone_number: String

### Holdings Subcollection:
* title: string
* content: string (Markdown)
* order: number
* quizId: string (reference to Quizzes)

### Transactions Subcollection:
* type: string ("buy" or "sell")
* symbol: string
* quantity: number
* price: number
* cost: number (set if buy)
* return: number (set if sale)
* timestamp: timestamp

### Feedbak Collection:
* feedback: string
* rating: number
* userID: string