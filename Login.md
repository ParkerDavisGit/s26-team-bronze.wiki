#### Author: Parker Mullenax
---
# Login Page

## Purpose
The Login Page allows registered users to securely access their Spoiler Alert accounts using their email address and password.  Unregistered users will be able to navigate to the registration page to create an account.

---
## Layout

| Component | Description |
| :--- | :--- |
| Email Address Field | Allows the user to enter their registered email address |
| Password Field | Allows the user to enter their account password |
| Remember Me Checkbox | Allows the user to stay logged in |
| Forgot Password Link | Navigates the user to the password recovery process |
| Sign In Button | Submits the login credentials for authentication |
| Register Link | Redirects users to the account registration page if they do not have an account |
| Continue as Guest Button | Allows users limited access without logging in |

<p>
<img width="274" height="521" alt="Screenshot 2026-05-01 145138" src="https://github.com/user-attachments/assets/27233a91-81f7-419f-b3a7-b642b4173f88" />
</p>

---

## Navigation
* **Entry:** Users can access the Login Page when
  * Initially accessing the Spoiler Alert website
  * Being redirected after new account registration
  * Attempting to access restricted features without authentication

* **Exit:**
  * Successful login redirects the user to the Home Page
  * Selecting the Register link navigates to the Registration Page
  * Selecting Continue as Guest navigates to the Home Page

## Related Tasks
* [ ] [How to Sign In](How-to-Sign-In)