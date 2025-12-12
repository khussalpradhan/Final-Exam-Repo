# README

Useful links:
===============================================
- App link: [https://dearme-csce606-proj3-group4-b2d840378be5.herokuapp.com/
](https://dearme-csce606-proj3-group4-b2d840378be5.herokuapp.com/)
- Sprint 1 Documentation (involves burndown): [https://tamu.slack.com/docs/T03GDG6CE/F09SWQNJ8P2](https://tamu.slack.com/docs/T03GDG6CE/F09SWQNJ8P2)
- Sprint 2 Documentation (involves burndown): [https://tamu.slack.com/docs/T03GDG6CE/F0A29DB8GTY](https://tamu.slack.com/docs/T03GDG6CE/F0A29DB8GTY)
- Daily Standup Notes: [https://tamu.slack.com/docs/T03GDG6CE/F09S2FUM4TU](https://tamu.slack.com/docs/T03GDG6CE/F09S2FUM4TU)
- [User Guide](docs/User_Guide.pdf)
- [User Story (Backlog) List](docs/User_Stories.pdf)
- Technical documentation: This README !

Project 3 Group 4 - DearMe
===============================================

This application is designed for sharing personal photos and videos privately, helping you create and preserve memories without any social media pressure, likes, comments, or public interactions.
You simply upload your moments, save them for yourself, and when you want, you can share them with friends, family, or others so they can relive those memories with you — no algorithms, no followers, just memories.

This is a Ruby on Rails 8 web application that uses **Google OAuth 2.0** for authentication and **PostgreSQL** as the database.\
Users sign in with their Google account to access a protected dashboard.

* * * * *

📎 Overview
-----------

-   Secure login using Google OAuth 2.0

-   PostgreSQL as the backing database

-   Rails 8 conventions and MVC structure

* * * * *

✅ Requirements
--------------

Make sure you have the following installed:

-   **Ruby** (version in `.ruby-version` )

-   **Rails 8**

-   **PostgreSQL**

-   **Git**

-   A **Google account** to create OAuth credentials

* * * * *

🔗 Clone The Repository
-----------------------

`git clone https://github.com/tamu-edu-students/project3-group4-repo.git
cd project3-group4-repo`

* * * * *

📦 Install Dependencies
-----------------------

Install all Ruby gems:

`bundle install`

If `bundler` is missing:

`gem install bundler`

* * * * *

PostgreSQL Setup
-------------------

### 1️⃣ Install PostgreSQL

**Ubuntu / Debian**

`sudo apt update
sudo apt install postgresql postgresql-contrib`

**macOS (Homebrew)**

`brew install postgresql
brew services start postgresql`

Make sure the PostgreSQL server is running before you continue. (run the below command if the postgresql is already installed)

**Ubuntu / Debian**

`sudo service postgresql start`

**macOS (Homebrew)**

` brew services start postgresql`

* * * * *

### 2️⃣ Set Password For `postgres` User

Open the PostgreSQL shell:

`sudo -u postgres psql`

Inside the `psql` prompt:

`ALTER USER postgres WITH PASSWORD 'your_password_here';`

* * * * *

### 3️⃣ Set Database Environment Variables

In your terminal session, set:

```
export PGUSER=postgres

export PGPASSWORD=your_password_here

export PGHOST=localhost

```

These must be set in every terminal where you run Rails commands.
These command shall be run after starting the postgres server. (i.e, these commands shall be executed sequentially when you start working with ubuntu in a new terminal/session)

* * * * *

🔑 **Google OAuth Setup**
-------------------------

The app uses Google OAuth via the callback URLs:

`http://localhost:3000/auth/google_oauth2/callback`\
`http://127.0.0.1:3000/auth/google_oauth2/callback`

* * * * *

### **1️⃣ Create OAuth Credentials in Google Cloud Console**

#### **Step 1 --- Open the Google Cloud Console**

Go to:\
👉 **<https://console.cloud.google.com>**

Make sure you are logged in with your Google account.

* * * * *

### **Step 2 --- Create a New Project (or Select an Existing One)**

At the top-left corner:

1.  Click the **Project Selector** dropdown

2.  Press **New Project**

3.  Enter:

    -   **Project name** → for example: `Rails-Google-OAuth-App`

    -   **Organization** → leave default (for personal Google accounts)

4.  Click **Create**

⭐ *If you already have a project created earlier, you may select it instead.\
Just ensure that everyone on your team uses the **same project** for OAuth setup.*

* * * * *

### **Step 3 --- Open the OAuth Consent Screen**

In the left sidebar:

**APIs & Services → OAuth Consent Screen**

* * * * *

### **Step 4 --- Set User Type**

Choose:

-   **External** → recommended for local development and team usage

Click **Create**.

* * * * *

### **Step 5 --- Configure OAuth Consent Screen (Important)**

You must fill out the following fields:

-   **App name** → Choose anything (ex: `Memories App Local OAuth`)

-   **User support email** → Your Google email

-   **Developer contact email** → Your Google email

-   **App logo** (optional)

-   **App domain** (optional for local dev)

Scroll down, click **Save and Continue**.

You will then reach the **Scopes** page:

-   Leave scopes **as default** for now

-   Click **Save and Continue**

You will reach the **Test Users** page:

* * * * *

### ⭐ Add Team Members (Required for Development Mode)

Since the app uses "External" user type **and is in Testing mode**, only **test users** can sign in.

1.  In the **Test Users** section of the OAuth consent screen

2.  Click **Add Users**

3.  Enter the **email addresses of all team members** who need to test login

    -   Example:

        -   `yourname@gmail.com`

        -   `teammate@gmail.com`

        -   `anothermember@gmail.com`

4.  Click **Save**

All added users can now sign in using Google OAuth during development.

⚠️ **Important:**\
If a team member is not added as a test user, they will get:

> "Error 403: access_denied --- This app is not verified"

* * * * *

### **Step 6 --- Open Credentials Page**

Left menu:

**APIs & Services → Credentials**

* * * * *

### **Step 7 --- Create OAuth Client ID**

Click:

**Create Credentials → OAuth Client ID**

* * * * *

### **Step 8 --- Choose Application Type**

Choose:

-   **Web Application**

Enter a name like:

-   `Rails Local OAuth Client`

* * * * *

### **Step 9 --- Add Authorized Redirect URIs**

Under **Authorized redirect URIs**, add:

`http://localhost:3000/auth/google_oauth2/callback`\
`http://127.0.0.1:3000/auth/google_oauth2/callback`

These are required for local development.

* * * * *

### **Step 10 --- Create Credentials**

Click **Create**.

Google will show:

-   **Client ID**

-   **Client Secret**

Copy both.

* * * * *

### **Step 11 --- Store Client ID and Secret Key in `.env` File**

After Google shows you the **Client ID** and **Client Secret**, you must add them to your local environment.

Inside the **project root folder**, create a file named:

`.env`

Then add the following lines:

```
GOOGLE_CLIENT_ID=your_google_client_id_here
GOOGLE_CLIENT_SECRET=your_google_client_secret_here
```

Save the file.

> 🔒 **Important**\
> Do not commit these values to Git, GitHub, or any public place.

* * * * *

Token Encryption Key Setup
-----------------------------
The application uses a symmetric encryption key to encode and decode sharing tokens.
This key must be generated locally and stored in the
`TOKEN_ENCRYPTOR_STRICT_BASE64_ENCODED_KEY` as an environment
variable, i.e. in your `.env` file.

Follow these steps to generate it:

1. Open a Rails console:

    `bin/rails console`

2. Get the required key length:

    `len = ActiveSupport::MessageEncryptor.key_len`

3. Generate a random salt:

    `salt = SecureRandom.random_bytes(len)`

4. Decide a secret to use for key generation (this should
   be something private like a passowrd !):

    `secret = "your-very-own-secret"`

5. Generate the binary encryption key:

    `key = ActiveSupport::KeyGenerator.new(secret).generate_key(salt, len)`

6. Base64-encode the key so it is safe to store:

    `encoded = Base64.strict_encode64(key)`

7. Copy the `encoded` string and add the following line to your `.env` file

    `TOKEN_ENCRYPTOR_STRICT_BASE64_ENCODED_KEY=<value from step 6 without enclosing double quotes>`

   For example, if the encoded prints "abc=", write `TOKEN_ENCRYPTOR_STRICT_BASE64_ENCODED_KEY=abc=` in your `.env` file

8. Optional: Verify the encoded key decodes correctly:

    `decoded = Base64.strict_decode64(encoded)`
    `key == decoded   # should return true`


* * * * *

🛠 Database Setup
-----------------

From the project root:

### Create the database

`bin/rails db:create`

### Run migrations

`bin/rails db:migrate`

Or use:

`bin/rails db:prepare`

This will create and migrate the database in one step.


* * * * *

🚀 Run The App Locally
----------------------

Start the Rails server:

`bin/rails server`

Open your browser and visit:

`http://localhost:3000`

You should see the login page with a **Continue with Google** button.

Flow:

1.  Click **Continue with Google**

2.  Sign in with your Google account

3.  Approve the requested permissions

4.  You will be redirected back to the app and taken to your dashboard

* * * * *

🧪 Test Suite
------------------------

The tests shall be executed using the below commands:

### To Prepare the Test database (e.g. first time, or after new migration)
`bundle exec rails db:test:prepare`

### RSpec

`bundle exec rspec`

### Cucumber

`bundle exec cucumber`


* * * * *

🧰 Useful Commands
------------------

* * * * *

| Task | Command |
| --- | --- |
| **Start Rails server** | `rails server` |
| **Start PostgreSQL server (Ubuntu/Debian)** | `sudo service postgresql start` |
| **Start PostgreSQL server (macOS Homebrew)** | `brew services start postgresql` |
| **Set PostgreSQL username** | `export PGUSER=postgres` |
| **Set PostgreSQL password** | `export PGPASSWORD=your_password_here` |
| **Set PostgreSQL host** | `export PGHOST=localhost` |
| **Create database** | `rails db:create` |
| **Run migrations** | `rails db:migrate` |
| **Prepare db (create + migrate)** | `rails db:prepare` |
| **Run RSpec tests** | `bundle exec rspec` |
| **Run Cucumber tests** | `bundle exec cucumber` |
| **Prepare test database** | `RAILS_ENV=test bin/rails db:prepare` |

* * * * *

🩺 Troubleshooting
------------------

### PostgreSQL connection errors

Common things to check:

-   Is the PostgreSQL service running

-   Are `PGUSER`, `PGPASSWORD`, and `PGHOST` set correctly

-   Can you connect manually with `psql`

### `redirect_uri_mismatch` or Google login failure

-   Verify that the redirect URI in the Google Cloud Console **exactly** matches:

    `http://localhost:3000/auth/google_oauth2/callback`

-   Check that `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` are set in the shell where you run `bin/rails server`

### Environment variables not found

-   Run `export` commands in the same terminal where you start Rails

-   If using `.env`, ensure your environment is actually loading it


Deploying the Application to Heroku
===================================

These steps assume you have a working local environment and can run the application locally.

1. Create the Heroku App and Heroku Postgres database:

   - Go to the Heroku Dashboard.
   - Create a new app.
   - Open the Resources tab.
   - Add the Heroku Postgres add-on using the Essential-0 plan or higher.

2. Add the required configuration variables in Heroku → Settings → Config Vars:

   Except, `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`, the process
   of obtaining the other configuration variable values has been described in
   local environment setup. (You can use same values as development for
   production or generate new ones, though the latter is recommended for
   serious apps)

   `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`,
   `TOKEN_ENCRYPTOR_STRICT_BASE64_ENCODED_KEY` correspond to variables
   with same name in your local `.env` file.

   The process of obtaining values for `AWS_ACCESS_KEY_ID` and
   `AWS_ACCESS_KEY_ID` has been described in the subsequent section
   [AWS setup steps](#configuring-aws-s3-for-production-file-storage)

   ```
   GOOGLE_CLIENT_ID
   GOOGLE_CLIENT_SECRET
   TOKEN_ENCRYPTOR_STRICT_BASE64_ENCODED_KEY
   AWS_ACCESS_KEY_ID
   AWS_SECRET_ACCESS_KEY
   ```

3. Log in to Heroku from your local machine:

    `heroku login`

4. Set the Heroku git remote (from inside your project folder):

    `heroku git:remote -a your-heroku-app-name`

5. Ensure the project contains a Procfile in the top-level directory with the following:

    ```
    release: bundle exec rails db:migrate && bundle exec rails db:seed
    web: bundle exec rails server -p $PORT
    ```

   Note: The release command should only run idempotent seeds.

6. Deploy the application:

    `git push heroku main`

   Heroku will build the application, run any release-phase commands, and start the web dyno.

7. Verify the deployment:

   - Open the deployed app URL in your browser.
   - Log in with a Google account that has been added as a test user in the Google Cloud OAuth settings.
   - Ensure you can reach the dashboard and use the application normally.


Configuring AWS S3 for Production File Storage
==============================================

0. Create a new or login in to your existing amazon AWS account.

1. Create an S3 bucket:

   - Open the AWS console and search for “S3”.
   - Create a new bucket.
   - Choose a unique bucket name such as “dearme-production-uploads”.
   - Select a region (example: us-east-1).
   - Leave the remaining settings as defaults for a private bucket.

2. Create an IAM user with S3 permissions:

   - Open the IAM service in AWS.
   - Create a new user (example: dearme-s3-user).
   - Attach the policy AmazonS3FullAccess or a more restrictive bucket-specific policy.
   - After creation, open the user, go to Security Credentials, and generate an access key.
   - Save the Access Key ID and Secret Access Key.

3. Add these credentials to the Heroku Config Vars under the names
   `AWS_ACCESS_KEY_ID` (Access Key Id) and `AWS_SECRET_ACCESS_KEY`
   (Secret Access Key)

4. Configure Rails to use S3 in production:

   In config/environments/production.rb: ensure the following is
   set `config.active_storage.service = :amazon`

   In config/storage.yml ensure the amazon service looks like this:

      ```
       amazon:
         service: S3
         access_key_id: <%= ENV["AWS_ACCESS_KEY_ID"] %>
         secret_access_key: <%= ENV["AWS_SECRET_ACCESS_KEY"] %>
         region: your-region-here
         bucket: your-bucket-name-here
      ```
5. Since you've made some changes to the repository for the sake of this setup,
   `git add` them, `git commit` them and ensure they exist in `main`
   (typically via merging `main` branch with the other branch where you
    must have made changes for the sake of AWS setup, if not directly in
    `main`).

6. Deploy updated configuration:

    `git push heroku main`

7. Verify uploads:

   - Log in to the production application.
   - Upload an image or video (i.e. attach one to a Post).
   - Confirm that the upload succeeds and appears in your AWS S3 bucket.


This completes the production deployment steps: deploying to Heroku, configuring AWS S3, and verifying the application in a production environment.


Database Diagram
==============================================
![Database Diagram](docs/diagrams/database_diagram.png)

System Diagram
==============================================
![System Diagram](docs/diagrams/system_diagram.png)

Architecture Decision Records (ADRs)
===============================================

## ADR 1 - Integrating Google OAuth 2.0 for user authentication

### Context

For user sign in functionality, we needed authentication that
was secure and easy to implement.

### Decision

We used Google OAuth 2.0 via omniauth rails gem for user authentication

### Consequences

- Advantage: Secure authentication
- Advantage: Easy to integrate with a rails app
- Downside: Only users having a google account could use the app

## ADR 2 - Integrating AWS for file storage

### Context

For attaching media files to a post, we needed the capability
to store files provided to our rails app.

### Decision

We used Rails ActiveStorage (interfaces smoothly with various cloud providers
like AWS S3) to handle files in our rails app

### Consequences

- Advantage: Standard rails feature, hence is well documented and easy to use.
- Advantage: Can seamlessly switch cloud provider just by changing configuration
without change in code

## ADR 3 - Generation of feed share token

### Context

For user feed share functionality, we needed to generate a link
that was unique to a user and cannot be determined unless the
user himself provides it to someone.

### Decision

We used an end point with a token that was generated using the user's
unique id and a time which indicated when the token would expire.

This token was generated using Rails ActiveSupport::MessageEncryptor
along with a secret key specific to our app which made the tokens
private (and not easily decipherable unless someone gains access to
our app's private key)

### Consequences

- Advantage: Secure feed sharing
- Advantage: Each token was unique per user and expired after a fixed time so
that a new one gets generated periodically (helpful in case the old token gets compromised due to some unforeseen reason)

Postmortem
==============================================

## Issue 1: Heroku deployment failures

**Date:** 12-04-2025
**Status:** Resolved
**Affected Areas:** Buttons that require user confirmation before action

### Summary

When our Rails 8 app was deployed to Heroku, we encountered
failures such as `solid_cable` table not defined (similar
errors for `solid_queue` and `cache`)

### Impact

We weren't abe to deploy our app and observe its behaviour in
production environments

### Root Cause

The rails version 8 assumes that the developer has configured:

- Cable (Websocket support)
- Cache
- Solid Queue (database based backend for ActiveJob)

### Resolution

We hadn't configured them and we don't even use them, so configuration
settings related to these three things had to be disabled/commented away
(See https://community.render.com/t/the-cable-database-is-not-configured-for-the-production-environment/26726)

## Issue 2: Javascript popups didn't work with data[:confirm]

**Date:** 11-25-2025
**Status:** Resolved
**Affected Areas:** Buttons that require user confirmation before action

### Summary

Dangerous buttons such as Delete (or logout) which should ask
for user confirmation before action did not lead to the usual
confimration popup (allowed Yes/Cancel choice) when the standard code
such as follows was used:

```
<%= button_to 'Logout',
              logout_path,
              method: :delete,
              data: {
                confirm: 'Are you sure you want to delete this item?'
              },
              class: 'btn btn-danger' %>
```

### Impact

No confirmation popups before performing dangerous actions which
is unexpected/startling for users using the web app. (Generally
we have become used to being asked for confirmation before performing
dangerous actions and absence of that feels odd)

### Root Cause

On rails 7+, `data[:confirm]` does not work. (See https://github.com/heartcombo/devise/issues/5448)

### Resolution

Use turbo confirm instead as follows:

```
<%= button_to "Log out",
              logout_path,
              method: :delete,
              class: "btn btn-danger",
              form: {
                data: {
                  turbo_confirm: "Are you sure you want to log out?"
                }
              } %>
```

Debug Pointers
===============================================

Below are several common issues that occur during setup, deployment, and production configuration, along with steps to debug each one.

-   Use puts page.html in acceptance tests to print the HTML that the test scenario is being subjected to for debugging test failures

1. Google OAuth redirect_uri_mismatch
-------------------------------------

Symptoms:
- Google returns an error saying “redirect_uri_mismatch”.
- The login screen redirects back to Google but fails before authentication.

How to debug:
- Open the Google Cloud Console → APIs & Services → Credentials.
- Edit your OAuth Client ID.
- Confirm that BOTH of the following are listed exactly:
      http://localhost:3000/auth/google_oauth2/callback
      http://127.0.0.1:3000/auth/google_oauth2/callback
- Make sure there are no trailing slashes or spaces.
- Restart your Rails server so updated environment variables reload.
- If in production (Heroku), add:
      https://your-heroku-app-name.herokuapp.com/auth/google_oauth2/callback


2. “Error 403: access_denied — app not verified”
------------------------------------------------

Symptoms:
- The Google login popup appears but instantly errors.
- Other team members cannot log in even though OAuth is configured.

How to debug:
- Go to Google Cloud Console → OAuth Consent Screen → Test Users.
- Verify that every teammate’s email is listed.
- Re-enter emails if necessary (Google is strict about exact matches).
- Only listed test users can authenticate during development/testing mode.
- If a team member has multiple Google accounts, confirm they are using the correct one.


3. Rails cannot connect to PostgreSQL
-------------------------------------

Symptoms:
- Commands like rails db:create or rails server fail.
- Heroku logs show “FATAL: role 'postgres' does not exist” or similar.
- Local development works inconsistently across terminals.

How to debug:
- Confirm PostgreSQL is running:
      Ubuntu:  sudo service postgresql start
      macOS:   brew services start postgresql
- Make sure the following environment variables are set in the same terminal where Rails is run:
      export PGUSER=postgres
      export PGPASSWORD=your_password_here
      export PGHOST=localhost
- Verify the “postgres” user actually exists by running:
      sudo -u postgres psql
      \du
- If the password is wrong, reset it:
      ALTER USER postgres WITH PASSWORD 'newpassword';
- Restart the Rails server after updating environment variables.


4. Heroku deployment succeeds but app fails to start
----------------------------------------------------

Symptoms:
- Heroku deployment succeeds but opening the app shows an Application Error.
- Heroku logs show missing credentials, missing database, or boot errors.

How to debug:
- Run:
      heroku logs --tail
- Look for errors such as:
      KeyError: ENV variable not set
      ActiveRecord::NoDatabaseError
      Missing encryption key
- Check Heroku Config Vars for:
      GOOGLE_CLIENT_ID
      GOOGLE_CLIENT_SECRET
      TOKEN_ENCRYPTOR_STRICT_BASE64_ENCODED_KEY
      AWS_ACCESS_KEY_ID
      AWS_SECRET_ACCESS_KEY
- If the issue is related to migrations, run:
      heroku run rails db:migrate
- If seeds failed and are required, run:
      heroku run rails db:seed


5. Active Storage uploads fail in production
--------------------------------------------

Symptoms:
- Uploading an image/video works locally but fails on Heroku.
- You see errors like “Missing credentials” or “Access Denied”.
- Uploaded files appear blank or disappear.

How to debug:
- Verify that production.rb contains:
      config.active_storage.service = :amazon
- Confirm your storage.yml amazon block matches your AWS bucket, region, and environment variables.
- Ensure that the IAM user has correct S3 permissions:
      AmazonS3FullAccess (or a restricted policy granting PutObject/GetObject)
- Check Heroku Config Vars for:
      AWS_ACCESS_KEY_ID
      AWS_SECRET_ACCESS_KEY
- Verify the bucket name and region are correct and exist in AWS.
- Check Heroku logs for detailed error messages:
      heroku logs --tail


End of Debug Tips Section
=========================

📝 Notes
--------

-   Never commit secrets like `GOOGLE_CLIENT_SECRET`, database passwords, or `.env` files

-   For team development, share only template files `.env`



* * * * *
