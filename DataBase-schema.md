Welcome to the proyecto-nube wiki!

MongoDB Atlas 

Schemas : 

## 1. Entities and Attributes

### a. User
* UserID (Primary Key)
* Name
* Email
* OAuthToken (for OAuth 2.0 identification)
* UserType (Participant, Organizer, Admin)

### b. Game
* GameID (Primary Key)
* OrganizerID (Foreign Key from User)
* GameArea (GPS coordinates and dimensions)
* Status (Active, Completed)
* WinnerID (Foreign Key from User, Nullable)

### c. Cache
* CacheID (Primary Key)
* GameID (Foreign Key from Game)
* Location (GPS coordinates)
* Hint (Text/Image)
* FoundByUserID (Foreign Key from User, Nullable)

### d. Participation
* ParticipationID (Primary Key)
* UserID (Foreign Key from User)
* GameID (Foreign Key from Game)
* JoinedDate

### e. CacheDiscovery
* DiscoveryID (Primary Key)
* CacheID (Foreign Key from Cache)
* UserID (Foreign Key from User)
* DiscoveryDate
* ProofImage

### f. ImageStorage
* ImageID (Primary Key)
* RelatedID (GameID or CacheID)
* ImagePath
* ImageType (Map, Hint, Proof)

## 2. Relationships
* User to Game: One-to-Many (One user can organize many games)
* Game to Cache: One-to-Many (One game has many caches)
* User to CacheDiscovery: One-to-Many (One user can discover many caches)
* Cache to CacheDiscovery: One-to-One (One cache is discovered once)
* Game to Participation: One-to-Many (Many users can participate in one game)
* ImageStorage: Polymorphic Association with Game and Cache

## 3. Normalization
* 3NF (Third Normal Form) is applied to remove transitive dependencies and ensure that data is stored only once. This helps in maintaining data integrity and reduces redundancy.
* User, Game, Cache, Participation, CacheDiscovery, and ImageStorage are individual entities with their own attributes, ensuring atomicity.
* Use of Primary and Foreign keys to establish clear relationships and ensure referential integrity.

## 4. Additional Considerations
* Indexing: Fields like UserID, GameID, CacheID, and Location should be indexed for faster query performance.
* Security: Store OAuth tokens securely and consider encryption for sensitive user data.
* Scalability: As the number of users and games grows, the database design should support scaling, especially for queries involving geospatial data.
* Cloud Storage for Images: Since the application deals with images, consider integrating cloud storage solutions for efficient storage and retrieval.

## 5. Technology Stack
* Database: MongoDB Atlas or Google Firestore, as suggested, both of which support NoSQL data models and are suitable for handling unstructured data like images and geospatial coordinates.
* Authentication: Integration with OAuth 2.0 providers like Google OAuth or Firebase Auth.
* This structure aims to cover all aspects of the Geocaching application, considering the requirements of user management, game organization, cache handling, and participation tracking, while ensuring data integrity, efficiency, and scalability.