# Functionalities and Design Details
## Eventual Connectivity Strategy
Bookyo uses an offline-first architecture with AWS Amplify DataStore, allowing users to access Listings, Books, and their Library from local storage when offline. Data is automatically synchronized with the cloud once connectivity is restored. Authentication flows explicitly handle network errors, providing clear feedback if login or registration attempts fail. User profiles are cached locally with SharedPreferences to ensure offline access. Publishing new listings requires an active connection to upload images and create records. This design ensures a fast, resilient, and user-friendly experience even under intermittent network conditions.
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

#### Notifications View
- Notifies users when a book has been created.
- Notifies the user when a book that he published is sold.
- Notifies the user who purchased the book when the book is shipped.
- Notifies the seller when the book reaches the buyer.

#### Publishing View
- Allows users to create books
- Access to the camera to take a picture of the book that will be uploaded to the application.
- Access to the device's photos to upload a photo in case you have a photo of the book in your camera roll.
- Displays a confirmation message if the book was uploaded successfully or an error message if it was not uploaded.

### Business Questions (BQs) for Sprint 3
#### BQ 1: Type 2 – Direct User Experience Improvement
- Question: Is detailed information (price, author, and image) correctly available for each listed book in the marketplace?
- Rationale: In Bookyo, the completeness of information in each listing directly impacts user trust and purchase decisions. Showing key details like price, author, and cover image improves the browsing experience and encourages engagement. This was implemented by navigating to the Book Detail View when tapping a listing, where all relevant information is displayed clearly.

#### BQ 2: Type 1 – App’s Telemetry
- Question: Is the book publishing process completed successfully at least 95% of the time?
- Rationale: In Bookyo, a reliable publishing flow is essential for user satisfaction and content growth. This question helps measure the stability of the publishing process, identifying errors or failures during image uploads or data saving, which are critical for maintaining trust and engagement in the app.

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

## Kotlin - Features Delivered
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


### Markeplace

#### Home View
- Shows the user a carousel of a portion of the books above a button where he/she can access the books available for purchase.
- Allows the user to access the publish book view

#### Notifications View
- Notifies users when a book has been created.
- Notifies the user when a book that he published is sold.
- Notifies the user who purchased the book when the book is shipped.
- Notifies the seller when the book reaches the buyer.

#### Search View
- Tabbed browsing between Listings (published books) and Books (all registered books).
- Listings Tab
- View all published Listings.
- Books Tab
- View all Books available in the database.
- Displays thumbnail, title, author, price, and description.

#### Publishing View
- Allows users to create books
- Access to the camera to take a picture of the book that will be uploaded to the application.
- Access to the device's photos to upload a photo in case you have a photo of the book in your camera roll.
- Displays a confirmation message if the book was uploaded successfully or an error message if it was not uploaded.

### Business Questions (BQs) for Sprint 3
#### BQ 1: Type 2 – Direct User Experience Improvement
- Question: On average, how many different price options for the same book are presented to the user during their browsing experience?
- Rationale: This is a Type 2 question because it directly relates to how users interact with the app while browsing books. By knowing how many different price options are shown for the same book, the system can improve the way offers are displayed. This directly impacts the user experience during daily usage and can guide changes that are visible to the user, like simplified listings or clearer deal recommendations.

#### BQ 2: Type 4 -  Benefits from data
- Question: What's the price distribution of books concerning their topics?
- Rationale: This question provides relevant information since we can better understand our market and build strategies around these trends. Additionally, we could use this to provide guidelines for our users and increase the chance of a successful purchase, ensuring a greater income for us.

#### BQ 3: Type 4 - Benefits from data
- Question: Which books have been interacted with the most over a specific time period?
- Rationale: By analyzing trends in specific titles or topics, we can later offer this information to publishers, bookstores, or university libraries so they can have a clearer view of what's in demand.

### Caching Strategy
The carousel uses pictures of books that might be of interest to the user. As this is on the home screen and there are few books, it may be required bsatsnte so it is stored in cache using glide.

### Eventual Connectivity Strategy
- We use AWS Amplify DataStore for eventual connectivity.
- Data related to published books (Listings) and registered books is synchronized automatically.
- When offline, the app presents the last known synchronized Listings and Books to the user.
- Login View handles network failures explicitly by displaying appropriate connection error messages.

### Local Storage Strategy
#### User Profile Caching on Login:
After a successful login, user details such as first name, last name, email, phone, and address are stored locally using SharedPreferences.
This avoids repeated calls to AWS Amplify every time the profile information needs to be accessed, optimizing app responsiveness.

### Multi-threading Strategies
- For multithreding, kotlin corrutines were used to generate worker threads while the main thread is in charge of painting on the screen.
- There are tasks that are performed asynchronously with suspended functions which also helps performance.

# APK Delivery 
## Flutter
[Flutter Bookyo APK](https://uniandes-my.sharepoint.com/:f:/g/personal/j_vargasr2_uniandes_edu_co/EnFmlLOcGDREhVN0_ePwPUIBOhHi25mjnhNhv1axOAK9EQ?e=jfhzKD)

Firebase: https://appdistribution.firebase.dev/i/7826dc552e5c681e

## Kotlin
[Kotlin Bookyo APK](https://uniandes-my.sharepoint.com/:u:/g/personal/l_ariasf_uniandes_edu_co/Ee1T5ekNsKJDsBIB9bak2QQB4fG_o7FcG8Y_Vnmu1OaNcg?e=OMWbsf)

# Ethics Video
[OneDrive Video File](https://uniandes-my.sharepoint.com/:v:/g/personal/l_ariasf_uniandes_edu_co/EUjZAWK2q35CrkEdaJPTeWEBraGko4XyU5WNsgFEylpLOQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=RqPbnw)
