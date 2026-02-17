# Test Plan

## 1. Introduction

This document describes the testing strategy for the Student Management System.  
The purpose of this test plan is to ensure that all functional requirements are verified and validated properly.

---

## 2. Objectives

- Verify that all system requirements are implemented correctly.
- Ensure the system works as expected.
- Identify and fix defects before final submission.

---

## 3. Scope of Testing

The following features will be tested:

- User Registration
- User Login
- Profile Management
- Data Storage Security
- Email Notifications
- System Performance (Loading Speed)

---

## 4. Test Environment

- Operating System: Windows 10/11
- Browser: Google Chrome
- Network Speed: Minimum 10 Mbps
- Database: MySQL / SQLite
- Testing Type: Manual Testing

---

## 5. Test Cases

### Test Case 1 – User Registration

**Objective:** Verify that users can register successfully.

**Steps:**
1. Open the registration page.
2. Enter valid email and password.
3. Click Register.

**Expected Result:**
User account is created successfully and confirmation message is shown.

---

### Test Case 2 – User Login

**Objective:** Verify login functionality.

**Steps:**
1. Enter valid credentials.
2. Click Login.

**Expected Result:**
User is redirected to dashboard.

---

### Test Case 3 – Profile Update

**Objective:** Verify that users can update profile information.

**Steps:**
1. Login to the system.
2. Go to Profile page.
3. Edit name or email.
4. Save changes.

**Expected Result:**
Profile information is updated successfully.

---

### Test Case 4 – Dashboard Load Time

**Objective:** Verify system performance.

**Steps:**
1. Login to the system.
2. Measure dashboard loading time.

**Expected Result:**
Dashboard loads within 3 seconds under normal network conditions.

---

### Test Case 5 – Email Notification

**Objective:** Verify that email is sent after registration.

**Steps:**
1. Complete registration.
2. Check email inbox.

**Expected Result:**
User receives email notification within 1 minute.
