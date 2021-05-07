# Title: For Login:

## Actor: User

### Scenario:

1. The actor has to open the homepage.

2. To log in to the webpage, the actor has to have an account.

3. If everything is okay, the actor will click the login button to log in to the portal.

4. Actor clicks the login portal and gives his/her credentials.

### Precondition:

1. The actor must have an account of the portal.

2. The actor must give proper credentials(login email and password) to log in.

### Postcondition:

1. Successful: The actor will start a login session and will be able to see all the contents of the portal and use the service.

2. Unsuccessful: The actor will be redirected to the landing page with a message "email or password invalid."

3. Exception: Redirect to a server error page with error code.

## Actor: Admin

### Scenario:

1. The actor has to open the homepage.

2. To log in to the webpage, the actor has to have an account of admin.

3. If everything is okay, the actor will click the login button to log in to the portal.

4. The actor clicks the admin login portal and gives his/her credentials.

### Exception:

1. The actor will be redirected to the landing page with the message "email or password invalid."

### Precondition:

1. The actor must have an account of the admin of the portal.

2. The actor must give proper credentials(login email and password) to log in.

### Postcondition:

1. Successful: The actor will start a login session and will be able to see all the contents of the portal and use the service.

2. Unsuccessful: The actor will be redirected to the landing page with a message "email or password invalid."

3. Exception: Redirect to a server error page with an error code.

## Actor: Communication Manager

### Scenario:

1. The actor has to open the homepage.

2. To log in to the webpage, the actor has to account for the Communication Manager.

3. If everything is okay, the actor will click the login button to log in to the portal.

4. The actor clicks the Communication Manager login portal and gives his/her credentials.

### Exception:

1. The actor will be redirected to the landing page with the message "email or password invalid."

### Precondition:

1. The actor must have an account of the admin of the portal.

2. The actor must give proper credentials(login email and password) to log in.

### Postcondition:

1. Successful: The actor will start a login session and will be able to see all the contents of the portal and use the service.

2. Unsuccessful: The actor will be redirected to the landing page with a message "email or password invalid."

3. Exception: Redirect to a server error page with an error code.

## Actor: Owner

### Scenario:

1. He / She has full control over the project/application.

### Exception:

1. If sold to another person or company.

### Precondition:

1. The actor must have a device with an internet connection

2. The actor must own this project.

3. The owner must know about the project and system.

### Postcondition:

1. Successful: The actor will start a login session and will be able to see all the contents of the portal and use the service.

2. Unsuccessful: The actor will be redirected to the landing page with a message "email or password invalid."

3. Exception: Redirect the main page.

# Title: Search Option

## Actor: User

### Scenario:

1. The users will be able to see other registered people.

2. The user will be able to add them to chat. 

### Exception:

1. Sometimes, other registered users will not be visible in the search option.

### Precondition:

1. The user must have a device with an internet connection

2. The user should have a verified profile in the system.

### Postcondition:

1. Successful: The user will see other users.

2. Unsuccessful: The user won't be able to see other users.

3. Exception: No network connection. 

# Title: Log in and Logout

## Actor: User

### Scenario:

1. The user must have a valid email.

2. The users must have a profile in the system.

### Exception:

1. Error might occur.

### Precondition:

1. The user must have a device with an internet connection

2. The user should have a profile registered in the system first.

### Postcondition:

1. Successful: The user will be able to log in or log out.

2. Unsuccessful: Error will occur.

3. Exception: No network connection.

# Title: Feedback

## Actor: User

### Scenario:

1. Users will be able to see their profile page history.

2. User can check their history by the date they were assigned to them.

### Exception:

1. Sometimes, the system can give the wrong feed

### Precondition:

1. The user must have a device with an internet connection

2. The user must be approved by the owner.

3. Be familiar with the system.

### Postcondition:

1. Successful: The user gets feedback from the system.

2. Unsuccessful: The user doesn't get any feedback due to a network problem.

3. Exception: Redirect the main page.

