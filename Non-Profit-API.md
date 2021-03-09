# Signing Up
### Post: "/np-signup"
Creates a user account, creates a document for the user, saves the passed data into the document, authenticates the user, and finally returns a valid JWT access token that is valid for 60 minutes. This endpoint performs all necessary field validation (email is checked for validity...)

### Request Parameters:
* **npEmail**: _string - required_ - The non profits email. They will use this to login.
* **npPhoneNumber**: _string - optional_ - The non profits phone number.
* **npDisplayName**: _string - required_ - The non profit must pick a name that will be display on their public profile **Not Unique**
* **npCountry**: _string - required_ - The main country in which the non profit operates out of.
* **npWebsite**: _string - optional_ - The non profits current public website.
* **npPassword**: _string - required_
* **npConfirmPassword**: _string - required_

### Response JSON:
* **Token**: _string - status code_=200 - An access token valid for 60 minutes.
### Response Error:
* **Email Taken**: _status_=400 - _json_: {message: "Email is already taken"}
* **Password**: _status_=500 - _json_: {error: password error message}
* **Unknown Error**: _status_=500 - _json_: {error: error_message}


# Logging In
### Post: "/np-login"
Logs in the user with firebase and returns a JWT access token that is valid for 60 minutes. The is endpoint will make sure the email passed is valid and exists in the database.

### Request Parameters:
* **npEmail**: _string - required_ - The email the non profit used to create their account.
* **npPassword** _string - required_ - The password the non profit used to create their account.

### Response JSON:
* **Token**: _string - status_=200 - An access token valid for 60 minutes.
* **Invalid input**: _status_=400 - _json_: {errors: {npEmail: error_message, npPassword: error_message}}
* **Unable to Login**: _status_=403 - _json_: {error: error_message}

### Response Error:


# Retrieving non-profit profile
### Get: "/get-non-profit"
Retrieves all the data in a non-profits document. If a non-profit UID is passed in the request body then the data from that non-profit is returned. Otherwise, if no UID is passed in the request body then the endpoint attempts to use the UID of the current logged in non-profit. E.g. if a non-profit logs in you can get this endpoint and it will return the profile for the currently logged in non-profit.

### Request Parameters:
* **uid**: _string - optional_ - The uid of a non-profit

### Response JSON:
* **Account not found**: _status_=404 - _json_: {error: "Account doesn't exist"}
* **Unknown Error**: _status_=500 - _json_: {error: error_message}

# update profile image
### Post: "/update-np-profile-img"

### Request Parameters:
* **file**: _jpg/png - required_ - A jpg or png image to use as the non-profits profile picture

### Response JSON
* **Success**: _status_=200 - _json_: {message: "Image uploaded successfully"}
* **Wrong file type**: _status_=400 - _json_: {error: "Wrong file type"}
* **Unknown Error**: _status_=500 - _json_: {error: error_message}

