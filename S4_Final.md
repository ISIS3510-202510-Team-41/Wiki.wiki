# App Implementation and Definition

<details>
<summary><h2> Value Proposition Bookyo</h1></summary>
<be>

Bookyo is a student-centered marketplace designed to solve the inefficiencies surrounding the acquisition and resale of books within the university. Our value proposition is based on three pillars: affordability, accessibility, and community trust.
### Problem-Solution Fit
Students currently face high textbook costs, unreliable second-hand sources, and limited library availability. Bookyo offers a centralized, structured, and real-time platform that solves these issues by connecting students directly through verified listings and secure transactions.


### Implemented Features That Support Our Value Proposition
| Feature               | Description                                                           | Impact                                                    |
|-----------------------|-----------------------------------------------------------------------|------------------------------------------------------------|
| **Login & Register**  | Secure onboarding and identity control for users.                    | Builds trust and accountability in the community.         |
| **Book Verification (ISBN)** | Validates book metadata using ISBN.                              | Ensures accuracy in listings and reduces edition mismatches. |
| **Book Listing & Publishing** | Users can upload and publish books with photos, edition details, annotations, etc. | Increases inventory and book availability.                |
| **Book Carousel (Home)**     | Highlights featured books and recommendations.                   | Improves visibility and discovery of high-demand books.   |
| **User Listings (UserPublish)** | Personalized library of published listings per user.           | Simplifies tracking of what a user is selling or managing. |
| **Shopping Cart (Book Basket)** | Allows buyers to manage selected books before purchase.         | Streamlines the transaction process.                      |


### Implemented Business Questions (BQs) & Data Collection
We use in-app analytics and business questions to understand user behavior and improve platform value:
- Most searched books. Helps in curating personalized recommendations.


### Revenue Model Justification
Our app's revenue model aligns with our user base and functionality:
- Commission-based model ensures monetization per transaction while maintaining user affordability.
- In-app ads leverage our segmented and engaged student audience, offering targeted ad opportunities.
- Data monetization allows us to provide anonymized insights to libraries and academic suppliers, improving their inventory decisions.

### Why Bookyo Stands Out
Bookyo creates a circular economy around books in the university:

- Books gain second lives by being reused among students.
- Trust is built through verified users and transparent listings.
- Sustainability is promoted by reducing book waste and encouraging sharing.
- Insightful data makes the app smarter over time for both users and stakeholders.

In essence, Bookyo bridges the gap between supply and demand of books on campus with a reliable, secure, and efficient mobile solution.
</details>


<details>
<summary><h2> Flutter - Micro-Optimization implementation</h1></summary>
<be

...

</details>


<details>
<summary><h2> Flutter - Features Delivered</h1></summary>
<be>
 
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

</details>




<details>
<summary><h2> Kotlin- Features Delivered</h1></summary>
<be

...

</details>