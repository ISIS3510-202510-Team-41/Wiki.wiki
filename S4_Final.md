# App Implementation and Definition

<details>
<summary><h1> Value Proposition Bookyo</h1></summary>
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
<summary><h1> Flutter - Micro-Optimization implementation</h1></summary>
<be>

## Micro-Optimization: Preventing `notifyListeners()` During Build Phase
#### Problem
While initializing views such as `UserLibraryView` and `HomeView`, we encountered a critical runtime error in Flutter:

This error occurred because our `BooksViewModel` triggered a `notifyListeners()` during the widget's `initState()`. At that moment, the Flutter widget tree was still being built, and the framework does not allow state changes during the build phase.

#### Why It Happens
Calling `notifyListeners()` (or `setState()`) while Flutter is building widgets violates its rendering contract. It leads to inconsistent UI states, skipped builds, or crashes.

![image](https://github.com/user-attachments/assets/f2d36c60-954c-4483-9d15-b26ae0f90413)

In our case, the problematic code was:

**File:** lib\views\user_library\user_library_view.dart
```dart
@override
  void initState() {
    super.initState();
    Future.microtask(() {
      context.read<BooksViewModel>().fetchUserListings();
    });
```
**File:** lib\views\home_view.dart
```dart
@override
  void initState() {
    super.initState();
    // Esto asegura que se carguen los libros y listings al iniciar la app
    Future.microtask(() {
      final booksVM = Provider.of<BooksViewModel>(context, listen: false);
      booksVM.fetchBooks();
      booksVM.fetchPublishedListings();
    });
  }
```
### Solution
We replaced all calls to Future.microtask(...) with:

```dart
WidgetsBinding.instance.addPostFrameCallback((_) {
  if (mounted) {
    // Safe state updates here
  }
});
```
This ensures:
- The widget tree is fully built before updates.
- The UI stays consistent and stable.
- Lifecycle methods like didPush and didPopNext are safe to use for state refreshes.

#### Benefits
- Eliminates runtime crashes due to premature state updates.
- Improves performance by aligning with the correct Flutter lifecycle.
- Code is now more robust and ready for navigation-based refreshes.


## Micro-Optimization: Preventing Unnecessary Re-Renders in Listing Views
#### Problem
While profiling views like BooksTab, ListingsTab, and SearchView, we identified excessive re-renders caused by state updates that affected the entire widget tree, even when only a portion of the UI had changed. This led to frame drops, UI jank, and inefficient CPU usage — especially when loading book listings from the backend.

#### Why It Happens
In Flutter, calling notifyListeners() in a ChangeNotifier or using setState() indiscriminately causes all dependent widgets to rebuild. If the entire tree (e.g., containing multiple tabs or scrollable lists) listens to state changes that only affect a small portion, it results in unnecessary widget builds and redundant repaints.

![image](https://github.com/user-attachments/assets/e4a05408-db1a-4c23-aa54-1559be37a68e)

In our case, both BooksViewModel and UserLibraryViewModel exposed data such as listings through broad listeners, triggering full rebuilds of the view instead of partial updates.

### Solution
1. **Component Refactor**:
   - Extracted image and detail rendering logic from `BookDetailView` into reusable widgets: `_BookImageSection` and `_BookDetailsSection`.
   - Simplified UI logic by separating concerns, improving readability and maintainability.
2. **Debounced Input Handling**:
   - Added `debounce` mechanism in:
     - `LoginView`
     - `RegisterView`
     - `VerifyEmailView`
     - `PublishScreen`
   - Debounce delays input-triggered state updates to reduce unnecessary re-renders and visual lag.
3. **UserProfileView and UserLibraryView Modularization**:
   - Refactored loading and loaded profile UI into `_ProfileLoadingInfo` and `_ProfileInfo` widgets.
   - Introduced reusable `InfoTile` component for consistent user data display.
   - Se modularizó la vista UserLibraryView y se optimizó el uso de Provider con context.select para reducir renders innecesarios y mejorar el 
     rendimiento en la carga de listados.
4.  **UX Consistency**:
   - Modified `_HomeScreen` to use context-based navigation for `_onItemTapped`, removing prop dependency.
   - Ensured every major form field across login, registration, verification, and publishing screens benefits from responsive, debounced updates.

### Files Updated
- `book_detail_view.dart`
- `login_view.dart`
- `register_view.dart`
- `verify_email_view.dart`
- `publish_screen.dart`
- `user_profile_view.dart`
- `home_view.dart`
- `user_profile_view.dart`


#### Benefits
- Prevents UI jank during fast typing.
- Avoids redundant widget rebuilds.
- Provides a smoother user experience by reducing flickers.
- Enforces modular widget design for better testing and reuse.


</details>


<details>
<summary><h1> Flutter - Features Delivered</h1></summary>
<be>

## SPRINT 2 
### HomeView
- Vista principal con AppBar, BottomNavigationBar y navegación entre 5 secciones.
- Usa IndexedStack para mantener el estado de cada vista.
- Llama a fetchBooks() y fetchPublishedListings() en initState().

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

### MarketPlace
#### Publishing View
- Allows users to create books
- Access to the camera to take a picture of the book that will be uploaded to the application.
- Access to the device's photos to upload a photo in case you have a photo of the book in your camera roll.
- Displays a confirmation message if the book was uploaded successfully or an error message if it was not uploaded.


## SPRINT 3 
### MarketPlace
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

#### BookDetailView
- Public view showing details of a listed book.
- Displays: cover image, title, author, price, and ISBN.
- Includes Add to Cart and Back buttons.
- Animated with slide and fade transitions; loads image from S3.

#### Notifications View
- Notifies users when a book has been created.
- Notifies the user when a book that he published is sold.
- Notifies the user who purchased the book when the book is shipped.
- Notifies the seller when the book reaches the buyer.



## SPRINT 4 
### Home
#### Book Carousel
- Displayed in the “Browse Books” section.
- Shows featured listings with image, title, author, and price.
- Uses CarouselSlider and filters only valid image URLs.

### MarketPlace
#### UserBookDetailView
- Management view for books published by the current user.
- Similar layout to BookDetailView.
- Buttons: Edit (opens PublishScreen) and Delete (with confirmation dialog).

#### UserLibraryView
- Lists all books published by the logged-in user.
- Each card shows cover image, title, author, and price.
- On tap, opens UserBookDetailView.
- Automatically refreshes when returning after a deletion.


### Business Questions (BQs) for Sprint 3
#### BQ 1: Type 2 – Direct User Experience Improvement
- Description:This question evaluates whether every book listed in the marketplace provides complete and essential details such as price, author name, and cover image. Ensuring this information is always visible enhances the user's confidence and simplifies decision-making during browsing.
- Rationale: In Bookyo, the clarity and completeness of listing details directly influence user engagement. Users are more likely to trust and interact with listings that present accurate metadata. This has been addressed by implementing a dedicated Book Detail View, which is triggered when tapping on any listing. This view consolidates all key information in a visually appealing and accessible format.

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
<summary><h1> Kotlin- Features Delivered</h1></summary>
<be

...

</details>