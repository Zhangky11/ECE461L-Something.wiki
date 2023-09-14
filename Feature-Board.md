**User management**
* A sign in area where users can sign in providing their username, userid, and password. If user clicks new user, display a pop up that allows them to enter a new userid and password
* An area where users can create new projects, by providing project name, description, and projectID
* An area where users can choose to login to existing projects
* A database where you can save user information and project information
* An API to access information stored in the database
* Security features to encrypt the userid and password

**Resource management**
* A display area which shows the capacity of HWSet1 and HWSet2
* A display area which shows the availability of HWSet1 and HWSet2
* A database where the HW information can be stored and can be retrieved from
* A display area which shows how many units of HWSet1 and HWSet2 user wants to checkout and later check-in

**Technical Debt**
* Python is generally slower compared to some other programming languages. Without proper optimization, it can lead to performance issues under high loads, requiring additional work to enhance performance. Also, Python is bad at memory management.
* MongoDB's flexibility in handling schemaless data can lead to challenges in maintaining data integrity and consistency over time.
