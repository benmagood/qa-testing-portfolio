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