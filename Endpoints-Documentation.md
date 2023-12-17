# Endpoints

## User Authentication Endpoints

### Register a New User

- **Endpoint**: `/register`
- **Description**: Allows a user to register a new account.
- **Request Body**:
  - `name` (string): User's full name.
  - `email` (string): User's email address.
  - `password` (string): User's password.
  - `password_confirmed` (string): Confirmation of the user's password.
  - `role` (string): user need to chose the role.
- **Response**:
  - *Successful registration*: User need to verify the email.
  - *Registration failure*: Validation errors or an existing user with the same email.

### User Login

- **Endpoint**: `/login`
- **Description**: Handles user login requests.
- **Request Body**:
  - `email` (string): User's email address.
  - `password` (string): User's password.
- **Response**:
  - *Successful login*: User is redirected to home page.
  - *Login failure*: showing Error message.

### Forgot Password

- **Endpoint**: `/forgotPassword`
- **Description**: Allows a user to add exist email to create new password.
- **Request Body**:
  - `email` (string): User's email address.
- **Response**:
  - *Successful*: User need to check the email for creat new password.
  - *Registration failure*: Validation errors.

### Reset Password

- **Endpoint**: `/resetPassword`
- **Description**: Allows a user to add new password to change the old password.
- **Request Body**:
  - `password` (string): User's password.
  - `password_confirmed` (string): Confirmation of the user's password.
- **Response**:
  - *Successful*: password reseted seccessfoly .
  - *Registration failure*: Validation errors.

### User Logout

- **Endpoint**: `/logout`
- **Description**: Logs the user out of their account and redirected to the login page.


## Components Endpoints

### Apartments Component Endpoints

- **Endpoint**: `/apartments`
- **Description**: Allows a user to manage apartments.
- **for add new apartment**
- **Request Body**:
  - `building_ID` (string): building name.
  - `apartment_number` (string): apartment number.
  - `resident_name` (string): resident's name.
  - `resident_phone` (number): resident phone.
  - `resident_cin` (string): resident cin.
  - `condition` (string): resident condition (owner or rent).
  - `user_id` (string): login user.
- **Response**:
  - *Successful*: apartment created successfully.
  - *failure*: Validation errors or an existing apartment with the same cin.

### Edit Apartment Component Endpoints

- **Endpoint**: `/editApartment`
- **Description**: Allows a user to edit apartment.
- **for edit apartment**
- **Request Body**:
  - `building_ID` (string): building name.
  - `apartment_number` (string): apartment number.
  - `resident_name` (string): resident's name.
  - `resident_phone` (number): resident phone.
  - `resident_cin` (string): resident cin.
  - `condition` (string): resident condition (owner or rent).
  - `user_id` (string): login user.
- **Response**:
  - *Successful*: apartment updated successfully.
  - *failure*: Validation errors or apartment not found.


### payment Component Endpoints

- **Endpoint**: `/payment`
- **Description**: Allows a user to add new payment for an apartment.
- **for add a payment for an apartment**
- **Request Body**:
  - `user_id` (string): login user.
  - `apartment_id` (string): apartment id.
  - `payment` (string): payment status (paid or not paid).
  - `month` (number): payment month.
  - `year` (number): payment year.
  - `date` (date): payment date.
- **Response**:
  - *Successful*: payment done.
  - *failure*: server error Something went wrong.

### payment Component Endpoints

- **Endpoint**: `/paymentInvoice`
- **Description**: Allows a user to print invoice for the apartment that pay.
- **to take the invoice you need to click print button**