# SauceDemo – Login Test Cases

## Project Overview

**Application:** SauceDemo  
**Module:** Login / Authentication  
**Testing Type:** Manual Functional Testing  
**Environment:** Web Browser  
**Tested By:** Ben Magudu  
**Test Date:** 21 December 2026

## Test Case TC02 – Login with Empty Credentials

**Preconditions:**
- SauceDemo website is accessible.
- Login page has loaded successfully.

**Test Data:**
- Username: Empty
- Password: Empty

**Test Steps:**
1. Navigate to the login page.
2. Leave the username field empty.
3. Leave the password field empty.
4. Click Login.

**Expected Result:**
- An appropriate validation error is displayed.
- User remains on the login page.
- Access to the inventory page is denied.

## Test Case TC03 – Valid Username and Incorrect Password

**Preconditions:**
- SauceDemo website is accessible.
- Login page has loaded successfully.

**Test Data:**
- Username: standard_user
- Password: wrongpassword

**Test Steps:**
1. Navigate to the login page.
2. Enter a valid username.
3. Enter an incorrect password.
4. Click Login.

**Expected Result:**
- An error message is displayed.
- User remains on the login page.
- Access to the inventory page is denied.

## Test Case TC04 – Incorrect Username and Incorrect Password

**Test Data:**
- Username: wrong_user
- Password: wrongpassword

**Test Steps:**
1. Navigate to the login page.
2. Enter an incorrect username.
3. Enter an incorrect password.
4. Click Login.

**Expected Result:**
- An error message is displayed.
- User remains on the login page.
- Access to the inventory page is denied.

## Test Case TC05 – Incorrect Username and Valid Password

**Test Data:**
- Username: wrong_user
- Password: secret_sauce

**Test Steps:**
1. Navigate to the login page.
2. Enter an incorrect username.
3. Enter a valid password.
4. Click Login.

**Expected Result:**
- An error message is displayed.
- User remains on the login page.
- Access to the inventory page is denied.

## Test Case TC06 – Valid Username and Empty Password

**Test Data:**
- Username: standard_user
- Password: Empty

**Test Steps:**
1. Navigate to the login page.
2. Enter a valid username.
3. Leave the password field empty.
4. Click Login.

**Expected Result:**
- A password validation error is displayed.
- User remains on the login page.
- Access to the inventory page is denied.

## Test Case TC07 – Empty Username and Valid Password

**Test Data:**
- Username: Empty
- Password: secret_sauce

**Test Steps:**
1. Navigate to the login page.
2. Leave the username field empty.
3. Enter a valid password.
4. Click Login.

**Expected Result:**
- A username validation error is displayed.
- User remains on the login page.
- Access to the inventory page is denied.

# TC08 – Successful Login with Valid Credentials

**Module:** Login / Authentication  
**Test Type:** Positive Functional Testing  
**Priority:** High

### Preconditions
1. SauceDemo application is accessible and functioning.
2. User has an active, unlocked account.

### Test Data
- Username: `standard_user`
- Password: `secret_sauce`

### Steps to Execute
1. Navigate to the SauceDemo login page.
2. Enter the valid username.
3. Enter the valid password.
4. Click the Login button.
5. Observe the resulting page.

### Expected Result
1. The application should authenticate the user successfully.
2. The user should be redirected to the Products page.
3. The Products page should display the expected heading and product listings.

### Actual Result
The login was successful. The application redirected the user to the Products page, where the Products heading and product listings were displayed correctly.

**Status: PASS**