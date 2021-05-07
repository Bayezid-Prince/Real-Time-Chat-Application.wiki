# Title: For Login:

## Actor: User

### Scenario:

1. The actor has to open the homepage.

2. To log in to the webpage, the actor has to have an account.

3. If everything is okay, the actor will click the login button to log in to the portal.

4. Actor clicks the login portal and gives his/her credentials.

### Exception:

1. The actor will be redirected to the landing page with the message "email or password invalid."

### Precondition:

1. The actor must have an account of the portal.

2. The actor must give proper credentials(login email and password) to log in.

### Postcondition:

1. Successful: The actor will start a login session and will be able to see all the contents of the portal and use the service.

2. Unsuccessful: The actor will be redirected to the landing page with a message "email or password invalid."

### Exception: redirect to a server error page with error code.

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

### Exception: 

1. redirect to a server error page with an error code.

# Title: Feedback

## Actor: User

### Scenario:

1. Users will be able to see their profile page history.

2. User can check their prescriptions from a list where prescriptions will appear by the date they were assigned to them.

### Exception:

1. Sometimes, a doctor can give the wrong feed

### Precondition:

1. The user must have a device with an internet connection

2. The user must make appointments.

3. The user must need to follow the prescription.

### Postcondition:

1. Successful: The user faced no problem communicating with the doctor, followed the reports, and gives nice feedback to the doctor.

2. Unsuccessful: Due to the online e care system, Doctor didn’t give the user a proper solution.

### Exception: 

1. Redirect the main page.