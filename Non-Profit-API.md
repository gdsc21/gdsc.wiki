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
* **Token**: _string_ - An access token valid for 60 minutes.


# Logging In
### Post: "/np-login"
Logs in the user with firebase and returns a JWT access token that is valid for 60 minutes. The is endpoint will make sure the email passed is valid and exists in the database.

### Request Parameters:
* **npEmail**: _string - required_ - The email the non profit used to create their account.
* **npPassword** _string - required_ - The password the non profit used to create their account.

### Response JSON:
* **Token**: _string_ - An access token valid for 60 minutes.
