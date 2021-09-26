## 3.1 UI Requirements
As soon as the page loads, the user will have to choose between logging into an existing account or registering for a new account. The login/registration page will require a username and password field. All usernames and passwords will be encrypted and stored in a database that is only accessible by the developers. 

***

## 3.2 Functional Requirements
* ID: FR1  
**Login**   
Description: The user already possesses an account and uses the same username and password to login into their account.  
Rationale: To distinguish the different users that access the system.  
Dependency: -

* ID: FR2  
**Database for Login & Registration**     
Description: MongoDB will be used to store all user information such as their profiles and concealed information(passwords, contact info, email). This web service would rely on this data to update user details and grant permissions.   
Rationale: To store all user data that can be accessed online or offline.  
Dependency: FR1



