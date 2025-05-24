# App Implementation and Definition

<details>
<summary><h1> Value Proposition Bookyo</h1></summary>
<be>

Bookyo is a studentcentered marketplace designed to solve the inefficiencies surrounding the acquisition and resale of books within the university. Our value proposition is based on three pillars: affordability, accessibility, and community trust.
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

#### Search Bar Listings
- Filter bar by Title and Author.

## Business Questions (BQs) for Sprint 4
### Business Question (BQ) – Search Bar
**Question:** What are the most frequently used search terms in the book search bar?

**Type:**  Type 2 – Direct user experience improvement

**Justification:**  This question helps uncover user behavior patterns and interests based on their search activity. By understanding the most common search terms, the team can:

- Highlight trending books, authors, or categories on the homepage.
- Personalize recommendations and auto-suggestions.
- Improve content curation to reflect real-time user demand.

**Business Value:**  
- Enhance the relevance of user interactions with the search feature.
- Increase engagement by surfacing in-demand content.
- Drive strategic decisions in catalog expansion and UI personalization.

**Data Requirements:**  
- Aggregated search query logs.
- Frequency of each search term.

### Business Question (BQ) – Publish Reliability
**Question:** What percentage of attempted book publications fail due to connectivity issues or invalid data??

**Type:**  Type 1 – App’s telemetry

**Justification:**  This question evaluates the reliability and usability of the Publish feature. Identifying failed publishing attempts helps uncover bottlenecks and improve the user experience. Specifically, it allows the team to:

- Measure the effectiveness of the eventual connectivity strategy.
- Assess whether the form validations for ISBN, title, author, and price are clear and effective.
- Understand if failures are due to technical errors, poor UX, or lack of internet.

**Business Value:**  
- Increase the success rate of published listings.
- Reduce user frustration from unclear or preventable errors.
- Prioritize improvements in the publishing flow or network handling.
- Validate the robustness of the offline-first strategy and proactive validations.

**Data Requirements:**  
- Logs of publishing errors (categorized by reason: connectivity, validation, etc.).
- Total number of publishing attempts vs. successful publishes.
- Internet connectivity status at the time of publishing.
- Average time to complete a successful publish.


## 1. Multithreading / Concurrency  

- **Feature:** Concurrent parsing of published listings.
- **Description:**  
  To avoid UI freezing during heavy JSON processing, the app offloads the parsing of listings to a separate thread using Dart’s `Isolate.spawn` and `RootIsolateToken`.

- **Impact:**  
  - Keeps the UI smooth even with large datasets.
  - Improves perceived performance during data-intensive operations.

- **Implementation:**  
  - ViewModel: `BooksViewModel`
  - Function: `parseListingsInIsolate()`

---

## 2. Local Storage  

- **Feature:** Persistent local storage with SQLite.
- **Description:**  
  All public listings and user-saved books are stored locally using SQLite. When the app launches or loads a view, it reads from the local DB first, allowing offline access.

- **Impact:**  
  - Enables offline functionality.
  - Provides instant data load on app startup.

- **Implementation:**  
  - Service: `database_helper.dart`
  - ViewModels: `fetchPublishedListings`, `fetchUserLibraryBooks`

## 3. Caching  

- **Feature:** HTTP image caching with fallback.
- **Description:**  
  Images are loaded using `Image.network` with automatic OS-level HTTP caching. A custom `errorBuilder` provides a fallback image if loading fails.

- **Impact:**  
  - Reduces network usage and loading times.
  - Ensures consistent UX even in offline mode.

- **Implementation:**  
  - Used in all listing cards, user library, and carousel components.

## 4. Eventual Connectivity Strategy  

- **Feature:** Connectivity-aware data synchronization.
- **Description:**  
  Before making any API call, the app checks for internet access using `ConnectivityService.hasInternet()`. If offline, it displays cached data and avoids API requests.

- **Impact:**  
  - Prevents unnecessary failures and enhances reliability.
  - Ensures seamless transition between offline and online modes.

- **Implementation:**  
  - ViewModels: `fetchBooks`, `fetchPublishedListings`, `fetchUserLibraryBooks`, `fetchUserListings`
  - Auto-sync on foreground using `WidgetsBindingObserver`
  - Also is protected the edit feature of My published books. 

</details>




<details>
<summary><h1> Kotlin- Features Delivered</h1></summary>
<be>

## SPRINT 2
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

#### Home View
- Shows the user a carousel of a portion of the books above a button where he/she can access the books available for purchase.
- Allows the user to access the publish book view.

#### Publishing View
- Allows users to create books
- Access to the camera to take a picture of the book that will be uploaded to the application.
- Access to the device's photos to upload a photo in case you have a photo of the book in your camera roll.
- Displays a confirmation message if the book was uploaded successfully or an error message if it was not uploaded.

### BQs Sprint 2
#### BQ Type 1
- Question: Which is the functionality where the app crashes the most?

- Rationale: This question focuses on identifying the specific functionality or feature where the app experiences the most crashes. Understanding this is crucial for monitoring app performance, stability, and user experience. The goal is to highlight areas needing improvement to enhance the overall reliability of the app. This type of question relies on internal telemetry data, such as crash logs, and is primarily used by the development team to prioritize bug fixes and optimize the app.

#### BQ Type 3
- Question: Which features in the marketplace app have the lowest engagement, and should they be improved, replaced, or removed to enhance user experience?

- Rationale: This question helps identify underused features to optimize the app’s functionality. By analyzing user engagement data, the development team can decide whether to improve, replace, or remove these features to enhance usability and efficiency.

#### BQ Type 5
- Question: What is the total number of concurrent users?

- Rationale: This question caters to several stakeholders in several ways. As for the developers, concurrent users directly correlates with the amount of computational resources needed for the correct functioning of the application. The business side will also find this helpful as to know how many active users are there using the application at a given time.


## SPRINT 3
#### Search View
- Tabbed browsing between Listings (published books) and Books (all registered books).
- Listings Tab
- View all published Listings.
- Books Tab
- View all Books available in the database.
- Displays thumbnail, title, author, price, and description.

#### Notifications View
- Notifies users when a book has been created.
- Notifies the user when a book that he published is sold.
- Notifies the user who purchased the book when the book is shipped.
- Notifies the seller when the book reaches the buyer.

#### User profile View
- Display user’s full profile (name, email, phone, address).
- Logout functionality.

### BQs Sprint 3
#### BQ Type 2
- Question: On average, how many different price options for the same book are presented to the user during their browsing experience?

- Rationale: This is a Type 2 question because it directly relates to how users interact with the app while browsing books. By knowing how many different price options are shown for the same book, the system can improve the way offers are displayed. This directly impacts the user experience during daily usage and can guide changes that are visible to the user, like simplified listings or clearer deal recommendations.


#### BQ Type 4
- Question: What's the price distribution of books concerning their topics?

- Rationale: This question provides relevant information since we can better understand our market and build strategies around these trends. Additionally, we could use this to provide guidelines for our users and increase the chance of a successful purchase, ensuring a greater income for us.


#### BQ Type 4
- Question: Which books have been interacted with the most over a specific time period?

- Rationale: By analyzing trends in specific titles or topics, we can later offer this information to publishers, bookstores, or university libraries so they can have a clearer view of what's in demand.


## SPRINT 4
#### Listings View
- A search bar was created to search by book name in the listings view.

#### Wishlist View
- Allows user to create in a list the books that the user will potencially purchase.
- Allos the user to watch the books he/she had save.
- Allows the user to delete or add books to de list.

### BQs Sprint 4
#### BQ type 4
- Question: How many books are published per day?
- Rationale: This question helps the business understand the volume of user publications on the platform. Knowing how many books are published daily can be valuable for monetization strategies, such as partnerships with publishers, advertising opportunities, or data-sharing agreements with third-party companies interested in trends, genres, or authors.


#### BQ type 2
- Question: Which book is most frequently searched in the listings view?
- Rationale: This question aims to identify the most searched book by users, which can help the business optimize the listings view—such as highlighting popular titles, improving search relevance, or recommending trending books. These adjustments directly enhance the user experience by making it easier and more satisfying to find what they’re looking for.


## 1. Caching  

- **Feature:** Carousel image caching with Glide.
- **Description:**  
  Book images displayed in the home screen carousel are cached locally using Glide to reduce redundant network requests. Since the carousel shows a small set of frequently viewed books, caching ensures quick image loading.

- **Impact:**  
- Reduces loading times and improves responsiveness of the home screen.
- Enhances user experience by displaying images instantly, even on repeated visits.

- **Implementation:**  
  - Applied to the carousel component on the home screen using Glide’s image caching mechanism.


## 2. Local Storage 

- **Feature:** Offline form data persistence for user registration.
- **Description:**  
  When a user fills out the registration form and loses internet connection, the entered data is automatically stored locally. Once the connection is restored, the app retrieves the saved data to allow the user to resume the registration process without losing progress.
- **Impact:**  
- Prevents user frustration due to data loss from unexpected connectivity issues.
- Improves completion rates for the registration process by allowing seamless recovery.

- **Implementation:**
- Uses Jetpack Data Store to persist key-value pairs or typed objects for each field in the book listing form.


## 3. Local Storage 

- **Feature:** Offline draft saving for book listing form
- **Description:**  
When a user starts filling out the form to publish a book in the marketplace, the input data is stored locally in real-time. If the connection is lost or the user exits the app, the draft is preserved. Upon returning or regaining connectivity, the user can resume the listing process from where they left off.
- **Impact:**  
- Prevents loss of effort when publishing a book due to app closure or network issues.
- Encourages more users to complete the listing process by providing a seamless recovery mechanism.

- **Implementation:**
- Uses Jetpack Data Store to persist key-value pairs or typed objects for each field in the book listing form.


## 4. Multithreading / Concurrency

- **Feature:** All features that involve colling the back end are implemented with corroutines or suspended functions.
- **Description:**  
Backend calls and other long-running operations use Kotlin coroutines to run asynchronously without blocking the main thread. This ensures the UI remains responsive during data fetches or updates.
- **Impact:**  
- Improves app performance and responsiveness.
- Prevents UI freezes and enhances user experience during network or I/O operations.

- **Implementation:**
- Used Kotlin coroutines with suspend functions for asynchronous backend communication.
- Leveraged structured concurrency to manage lifecycle and cancellation of background tasks efficiently.


## 5. Eventual Connectivity

- **Feature:** Connectivity status monitoring with offline messaging on Home view.
- **Description:**  
The Home screen monitors the device’s internet connection using the ConnectivityChecker utility class based on Android’s ConnectivityManager. When there is no connection, a message informs the user that the internet connection was lost. The connectivity status is observed as a Flow, allowing real-time UI updates.
- **Impact:**  
- Improves user awareness about their connection status.
- Prevents confusion or frustration when the app cannot load fresh data due to lack of internet.

- **Implementation:**
- Utilizes Android’s ConnectivityManager and a custom ConnectivityChecker class that exposes connectivity changes as a Kotlin Flow.
- The Home view subscribes to this Flow to display an offline warning message dynamically.
- Connectivity callbacks are registered and unregistered automatically to track network availability without leaking resources.


</details>
<details>
<summary><h1> Kotlin- Micro-Optimization implementation</h1></summary>
<be

## Micro-Optimization: Preventing Persistent Connectivity Listener in Home View
#### Problem
In the Home view, the network connectivity checker was launching a new coroutine worker each time connectivity changed, without properly canceling previous ones. This led to a buildup of background tasks over time, causing sluggish UI behavior and inefficient resource use.

![Imagen de WhatsApp 2025-05-24 a las 03 21 05_ccbfad7e](https://github.com/user-attachments/assets/b8c9b3d0-838a-48e7-800e-4320655271f5)

### Solution
Refactored the ConnectivityManager to recycle the existing worker instead of launching a new one on every connectivity update, ensuring only one active listener is maintained at any given time.

After the implementation of the solution the profilling showed an improvement.

![Imagen de WhatsApp 2025-05-24 a las 03 41 16_a189ea15](https://github.com/user-attachments/assets/2bb79d5d-44b6-47ff-ad44-71f2f3497ec8)

- We also implemented additional micro-optimizations by offloading all backend calls to the Dispatchers.IO thread pool. This ensures that network and database operations run on a background thread optimized for I/O tasks, preventing the main thread from being blocked and maintaining a smooth and responsive user experience throughout the app.


</details>

# APK Delivery 
## Flutter
[Flutter Bookyo APK](https://uniandes-my.sharepoint.com/:f:/g/personal/j_vargasr2_uniandes_edu_co/EnFmlLOcGDREhVN0_ePwPUIBOhHi25mjnhNhv1axOAK9EQ?e=jfhzKD)

Firebase: https://appdistribution.firebase.dev/i/7826dc552e5c681e

## Kotlin
[Kotlin Bookyo APK](https://drive.google.com/file/d/1HVcBnf6qoSs2W9aqKFZV16j6mlm7f6dH/view?usp=sharing)


# Ethics Video
[Ethics Video Sprint 4](https://uniandes-my.sharepoint.com/:v:/g/personal/je_lopezu1_uniandes_edu_co/EQdoCdz7X6BOmcAUUY7XokUBEOhRZ_U9earufArs1AvQkw?e=FDzDIq)