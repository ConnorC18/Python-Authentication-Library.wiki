# Python Authentication Library Examples
## Contents
+ [Functions](https://github.com/ConnorC18/Python-Authentication-Library/wiki/Examples#functions)
+ [Usage](https://github.com/ConnorC18/Python-Authentication-Library/wiki/Examples#usage)
## Functions
###### Load Library
```PYTHON
from loginSystem import * # Loads the login library
```
###### Sign Up
```PYTHON
signup() # Will return True or the error message thrown by the function
```
###### Login
```PYTHON
login() # Will return True or "incorrectinfo" or "noaccount" depending on the error.
```
###### Check If User Is Logged In
```PYTHON
checkLoggedIn() # Will return True of False
```
###### Reset Password
```PYTHON
passwordReset() # Will return True or "noemail" or "wrongsecurityquestionanswer"
```
###### Session Info
```PYTHON
print(sessionInfo["username"]) # Will return the current logged in users, username
```
###### Logout
```PYTHON
logout()  # Will return True or "notloggedin"
```
## Usage

###### Check if signup worked
```PYTHON
out = signUp() 
if (out != True):
    print("Sign Up Error! Please try again.")
    error = out 
```
###### Check if login worked
```PYTHON
out = login()
switcher = {
    "incorrectinfo": "Error: Incorrect Login Details.",
    "noaccount": "Error: No Account in that name."    
}
print(switcher.get(out, "Unknown Error!"))
```
