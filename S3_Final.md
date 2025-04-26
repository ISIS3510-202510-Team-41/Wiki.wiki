# Sprint 3 - Deliverable Overview

# Functionalities and Design Details
## Flutter - Features Delivered
### Authentication
#### Login View
- User login using AWS Cognito.
- Local storage of user profile information using SharedPreferences.
- Offline login error handling for network failures.

#### Register View
- User registration with full profile (first name, last name, phone, address).
- Password strength validation (uppercase, lowercase, number, symbol).
- Email verification requirement after registration.
- Verify Email View
- Input of verification code sent via email.
- Creation of user profile in backend database after email verification.

#### User Profile View
- Display user’s full profile (name, email, phone, address).
- Logout functionality.

### Marketplace
#### Search View
- Tabbed browsing between Listings (published books) and Books (all registered books).
- Listings Tab
- View all published Listings.
- Tap on a listing to navigate to its detailed view.
- Books Tab
- View all Books available in the database.
- Book Detail View (Listings Detail)
- View detailed information of a listed Book (from the public marketplace).
- Displays thumbnail, title, author, price, and description.
- User Book Detail View (Manage My Listing)
- View and manage detailed information of a user's own listed book.
- Edit button (pending implementation).
- Delete listing functionality.

### Business Questions (BQs) for Sprint 3
- BQ 1:
- BQ 2: 
- BQ 3: 
- BQ 4: 

### Eventual Connectivity Strategy
- We use AWS Amplify DataStore for eventual connectivity.
- Data related to published books (Listings) and registered books is synchronized automatically.
- When offline, the app presents the last known synchronized Listings and Books to the user.
- Login View handles network failures explicitly by displaying appropriate connection error messages.

### Local Storage Strategy
#### User Profile Caching on Login:
After a successful login, user details such as first name, last name, email, phone, and address are stored locally using SharedPreferences.
This avoids repeated calls to AWS Amplify every time the profile information needs to be accessed, optimizing app responsiveness.

### Multi-threading Strategy
Flutter's natural concurrency model using async/await is leveraged.
All network and storage operations (login, fetching books, verifying email, publishing listings) are performed asynchronously to keep the UI smooth and responsive.

### Caching Strategy
#### AWS Amplify DataStore acts as the primary caching layer:
- Listings
- Books
- User Libraries
Data is always first loaded from local storage, then synchronized in the background when online. Additional manual local caching of user profile with SharedPreferences further enhances offline access.

# 10. APK Delivery and Test Device


# 11. Ethics Video

[Watch Ethics Video](URL_AQUI)
