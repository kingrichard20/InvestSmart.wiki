## Purpose
This outlines the Firestore database structure, ensuring data is organized efficiently for user progress, content, and simulations.
Database Diagram


## Collections and Documents
* Users: Stores user profiles. Each document ID is the user's UID.
* Lessons: Static content for educational modules. Document ID is lesson slug (e.g., "stock-basics").
* Quizzes: Quiz questions linked to lessons. Document ID is quiz slug.
* Portfolios: User-specific simulated portfolios. Document ID is auto-generated.
* Transactions: Records buys/sells in portfolios. Subcollection under Portfolios.

## Fields and Data Types
### User Account Collection:
* email: string
* displayName: string
uid: string
created_time: DateTime
photo_url: Image Path
chapter1_is_completed: Boolean
chapter1_is_completed: Boolean

* quizScores: array of maps (e.g., [{ quizId: string, score: number }])

### Holdings Subcollection (under user_account):
* title: string
* content: string (Markdown)
* order: number
* quizId: string (reference to Quizzes)

### Transactions Subcollection (under user_account):
* type: string ("buy" or "sell")
* symbol: string
* quantity: number
* price: number
* cost: number (set if buy)
* return: number (set if sale)
* timestamp: DateTime

### Feedbak Collection:
* feedback: string
* rating: number
* userID: string