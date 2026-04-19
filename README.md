Architecture:
Compare and contrast the types of frontend development you used in your full stack project, including Express HTML, JavaScript, and the single-page application (SPA).
This project uses two types of frontend development:
Express (Customer-Facing Site)
Built using HTML, CSS, JavaScript, and Handlebars (HBS)
Server-side rendering of pages
Uses MVC structure (routes, controllers, views)
Best for static and SEO-friendly content
Angular SPA (Admin Side)
Built using Angular framework
Client-side rendering
Uses components, services, and routing
Provides dynamic updates without page reloads
Supports forms, validation, and API integration
Key Differences:
Feature	             Express	                   Angular SPA
Rendering	           Server-side	               Client-side
Navigation	         Page reloads	               No reloads
Complexity	         Simpler	                   More advanced
Use Case	           Public site	               Admin interface
Why MongoDB (NoSQL)?
MongoDB was used because:
It stores data in flexible JSON-like documents
Works naturally with JavaScript-based applications
Easily integrates with Mongoose
Allows scalable and dynamic schema design
Ideal for storing travel data like trips, pricing, and descriptions
Functionality:
JSON vs JavaScript
JSON (JavaScript Object Notation) is a data format used for transferring data
JavaScript is a programming language
JSON is used to:
Send data from backend → frontend
Receive data from frontend → backend
Example:
Angular sends a JSON request to the API
Express processes it
MongoDB stores/retrieves data
Response is returned as JSON
This makes JSON the bridge between frontend and backend.
Refactoring & Reusable Components
Refactoring Examples
Fixed routing issues and component imports
Cleaned up API calls and service structure
Improved form validation logic
Organized Angular services for better separation of concerns
Benefits of Reusable UI Components
Reduced duplicate code
Easier maintenance
Consistent UI across the app
Faster development
Example:
TripCardComponent reused to display trip data
Shared services for API communication
Provide instances in the full stack process when you refactored code to improve functionality and efficiencies, and name the benefits that come from reusable user interface (UI) components.
Refactoring & Reusable Components
Refactoring Examples
Fixed routing issues and component imports
Cleaned up API calls and service structure
Improved form validation logic
Organized Angular services for better separation of concerns
Benefits of Reusable UI Components
Reduced duplicate code
Easier maintenance
Consistent UI across the app
Faster development
Example:
TripCardComponent reused to display trip data
Shared services for API communication
Testing
API Testing & Methods
The application uses RESTful API methods:
GET → Retrieve trips
POST → Create/login users
PUT → Update trips
DELETE → Remove trips
Testing included:
Verifying API endpoints using Angular services
Checking database updates in MongoDB
Logging responses in console
Ensuring correct data flow between frontend and backend
Methods for request and retrieval necessitate various types of API testRefactoring & Reusable Components
Refactoring Examples
Fixed routing issues and component imports
Cleaned up API calls and service structure
Improved form validation logic
Organized Angular services for better separation of concerns
Benefits of Reusable UI Components
Reduced duplicate code
Easier maintenance
Consistent UI across the app
Faster development
Example:
TripCardComponent reused to display trip data
Shared services for API communicationing of endpoints, in addition to the difficulties of testing with added layers of security. Explain your understanding of methods, endpoints, and security in a full stack application.
Reflection:
This course has significantly helped me progress toward my professional goals as a software developer. I gained hands-on experience building a complete full stack application using modern technologies.
Skills Developed
Full stack development using the MEAN stack
Angular component and service architecture
RESTful API design and integration
MongoDB database design with Mongoose
Authentication using JWT
Debugging and troubleshooting complex issues
Structuring scalable web applications
Career Impact
This project strengthened my ability to:
Build real-world applications from start to finish
Work with both frontend and backend technologies
Understand system architecture and data flow
Apply security best practices
These skills make me a stronger and more marketable candidate in the software development field.
