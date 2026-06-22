# Google OAuth Setup Instructions

## Overview
Your login page now includes a Google Sign-In button. Users can sign up or log in using their Google account.

## Steps to Enable Google Sign-In

### 1. Create a Google Cloud Project
- Go to [Google Cloud Console](https://console.cloud.google.com/)
- Create a new project or select an existing one
- Enable the Google Identity Services API

### 2. Create OAuth 2.0 Credentials
- Go to **Credentials** in the Google Cloud Console
- Click **Create Credentials** → **OAuth 2.0 Client IDs**
- Choose **Web Application**
- Add authorized JavaScript origins:
  - `http://localhost:8000` (for local testing)
  - Your production domain (e.g., `https://yourdomain.com`)
- Add authorized redirect URIs:
  - `http://localhost:8000/` (for local testing)
  - Your production URL

### 3. Get Your Client ID
- Copy your Client ID from the credentials page

### 4. Update index.html
In `index.html`, find this line:
```html
data-client_id="YOUR_GOOGLE_CLIENT_ID"
```
Replace `YOUR_GOOGLE_CLIENT_ID` with your actual Client ID from Step 3.

### 5. Test Locally
Run a local server:
```bash
# Using Python 3
python -m http.server 8000

# Using Node.js
npx http-server -p 8000

# Using PHP
php -S localhost:8000
```
Navigate to `http://localhost:8000` and test the Google Sign-In button.

## How It Works
1. User clicks the Google Sign-In button
2. Google's authentication dialog appears
3. After authentication, `handleCredentialResponse()` is called with a JWT token
4. The token is decoded to extract user email and name
5. The form is auto-filled and submitted
6. User submission is stored locally

## Notes
- The JWT token is decoded **client-side only** for demo purposes
- For production, validate and verify the token on a backend server
- The `projectInfo` field is auto-filled with "Signed up via Google OAuth"
