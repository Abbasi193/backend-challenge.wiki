### Step 1: Register Your Application

1. Go to the [Azure Portal](https://portal.azure.com/#home).
2. Use the search bar at the top to search for "App registrations".

![image](https://github.com/Abbasi193/backend-challenge/assets/48798551/e44f9c14-024d-4d6d-879d-8d8ee0653152)

3. Click on "App registrations" in the search results to navigate to the section.

![image](https://github.com/Abbasi193/backend-challenge/assets/48798551/38499728-3cff-4b3b-b812-3163869ecca6)

4. Click "New registration" and fill in the required details:
   - Name: Your app's name.
   - Supported account types: Choose Accounts in any organizational directory and personal Microsoft accounts.
   - Redirect URI: Choose platform as web, Set the value to the URI to http://localhost:3000/auth/callback.
5. Click "Register".
5. Navigate to newly registered app.

![image](https://github.com/Abbasi193/backend-challenge/assets/48798551/48d94d4c-a680-436b-9f2e-c3929b1e84ac)

### Step 2: Configure Client id and client secret

1. Copy Application (client) ID from app home page
2. Click on "Add a certificate or secret" -> "New client Secret"
3. Create a secret and copy "Value" of it
![image](https://github.com/Abbasi193/backend-challenge/assets/48798551/27cc619f-3d34-432e-9e39-9972ac7c24d9)

### Step 3: Configure API Permissions

1. In your registered application, go to "API permissions".
2. Click "Add a permission" -> "Microsoft Graph".
3. Select "Delegated permissions" and add the following permissions:
   - email
   - Mail.Read
   - Mail.ReadBasic
   - Mail.ReadBasic.Shared
   - IMAP.AccessAsUser.All
   - User.Read

![image](https://github.com/Abbasi193/backend-challenge/assets/48798551/b8b13ca9-dfb2-4ee9-9382-f962452eca66)

4. Click "Add permissions".

![image](https://github.com/Abbasi193/backend-challenge/assets/48798551/14ecc92c-70e4-4190-ae40-80bdf5f21772)

