# Requirements – Login & Registration Module

The demo app in `/app` follows these rules. Test cases in the Excel file are written against them.

| ID | Requirement |
|----|-------------|
| REQ-01 | A user can register with valid details |
| REQ-02 | Full name: required, 2–50 characters, letters and spaces only |
| REQ-03 | Email: required, valid format, unique (not case-sensitive) |
| REQ-04 | Phone: required, exactly 10 digits |
| REQ-05 | Password: required, 8–20 characters with at least one uppercase letter, one lowercase letter, one number and one special character |
| REQ-06 | Confirm password must match the password |
| REQ-07 | Terms and conditions must be accepted |
| REQ-08 | A registered user can log in with a valid email and password (email is not case-sensitive) |
| REQ-09 | Login shows clear messages for blank or invalid input |
| REQ-10 | The account locks after 3 consecutive failed login attempts |
| REQ-11 | Password is masked by default and can be shown/hidden |
| REQ-12 | Logout ends the session; the dashboard is accessible only when logged in |
| REQ-13 | A user can reset the password through Forgot Password; a reset also unlocks the account |
| REQ-14 | UI is consistent, usable and responsive across browsers |

## Messages used by the app

| Situation | Message |
|-----------|---------|
| Registration success | Registration successful! Please log in. |
| Blank required fields | Full name is required / Email is required / Phone number is required / Password is required |
| Invalid name | Name must be 2–50 letters and spaces only |
| Invalid email | Enter a valid email address |
| Duplicate email | This email is already registered |
| Invalid phone | Phone number must be exactly 10 digits |
| Weak password | Password must be 8–20 characters with uppercase, lowercase, number and special character |
| Password mismatch | Passwords do not match |
| Terms not accepted | You must accept the terms |
| Wrong login | Invalid email or password |
| Locked account | Account locked after 3 failed attempts. Reset your password to unlock. |
| Unknown email on reset | No account found with this email |
| Reset success | Password reset successful. Please log in. |
