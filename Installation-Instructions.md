1. Cloud Vendor Registrations:
    1. Register for GitHub account
        1. Go to https://github.com/ and sign up for a GitHub account.
        1. Note your username and password for later use.
		
    1. Register for Google Cloud Platform Account.
        1. Go to https://cloud.google.com/ 
        1. Use either a Google Gmail account or an email account to sign up for "Google Cloud Platform".
        1. Get in contact with a GCP representative to sign a BAA
        1. Sign in and you should reach Google Cloud Platform (GCP) Console.  The URL in the address bar should start with https://console.cloud.google.com.  This is also the URL to visit whenever you need to access your GCP project.
        1. Familiarize yourself with GCP Console, mainly its main menu (expandable by clicking on top-left corner).
	
1. Fork Github repositories.

    1. Go to https://github.com, and ensure you are logged in.

    1. Go to https://github.com/evandana/keep-ahope-gcp, and click the "fork" button on the top-right corner.
    1. Repeat it for https://github.com/evandana/keep-ahope
    1. Keep a note on the resultant fork repositories, for example, https://github.com/BPHC/keep-ahope-gcp and https://github.com/BPHC/keep-ahope.
	
       (Note: alternatively you can clone these repositories into your github account, which is slightly more complicated.)

1. Create Google Cloud Platform Project and Application

    1. Log into GCP Console (https://console.cloud.google.com).
    1. Go to https://console.cloud.google.com/projectcreate
    1. Select a Project Name and a Project ID (by default set to lower cases of Project Name).  Note that:
        1. Project name can be changed later.
        1. Project ID can't be changed and will be used as a part of your Project base URL.  So choose wisely.
		
1. Create Application (with GCP AppEngine)

    1. Continuing from Step 3 above, and use the Console's Main menu to navigate to AppEngine/Dashboard.  Select "Create Application".
    1. On the next page, Select "us-east1" as the Region, and click "Create app".
    1. On the next page, Select "Node.js" as language, and "Standard" as Environment.
    1. On the next page where "Resources" and "Deploy with Google Cloud SDK" are visible, , note a message at the bottom of the screen that says "Your App Engine App has successfully been created".  Select "I'LL DO THIS LATER".
	
1. Enable App Engine Admin API

    1. Go back to the GCP Console (https://console.cloud.google.com).
    1. Use Console's main menu to navigate to APIs & Services under PRODUCTS category.  The APIs & Services Dashboard should be displayed.  Click on the "ENABLE APIS AND SERVICES" link.
    1. You should see a page titled "Welcome to the new API Library".  In the search box ("Search for APIs & Services") below, type "App Engine Admin API".  App Engine Admin API should be found and a new page for it should load.
    1. Click the blue "ENABLE" button.

1. Create CloudSQL Instance and a database

    1. Use Console's main menu to navigate to SQL (under STORAGE category)
    1. On the page displayed, Select "Create Instance"
    1. On the next page, Select PostgreSQL
    1. On the next page, choose an Instance ID, a Default user password, and select "us-east1" as Region.  Then click "Create"  Note the InstanceID and the password for later use.
    1. Once it is reported that the instance has been created, navigate to Cloud SQL menu item again (or equivalently go to this URL: https://console.cloud.google.com/sql/instances), select the newly created instance.
    1. You should see the Overview page of this instance.  Click on "DATABASES" link in the middle part of the page, and click "Create database".
    1. In the popup message box, give the database a name, for example, ahopedb, and hit "Create".  This name only needs to be unique inside this Cloud SQL instance, so any simple name works.  Do note this database name for late use.
	
1. Create Build Infrastructure

    1. Go back to the GCP Console (https://console.cloud.google.com).
    1. Use Console's main menu to navigate to Cloud Build under TOOLS category (you may need to scroll down a bit), and select Triggers in the menu that pops up.
    1. On the next screen, it will alert you that "Cloud Build API not enabled".  Click the blue "Enable Cloud Build API"
    1. Then click "Create trigger".  At Step 1 "Select source", choose "GitHub", check the Consent Box and Continue.
    1. At Step 2 "Authenticate", you will be asked to sign into Github.  Provide the GitHub username (or email address) and Password to sign in.
    1. At Step 3 "Select repository", select the keep-ahope-gcp repository in the list.
    1. At Step 4 "Trigger Settings",
        - choose "keep-ahope-gcp-trigger" as the Name,
        - choose "develop" as Branch (this might change in the future)
        - choose "cloudbuild.yml" under "Build configuration",
        - leave everything else at their default,
    1. Click "Create trigger".
    1. On the next page, you should see a trigger has been created and you will be able to click on "Run trigger" click and choose a GIT branch in the drop-down list to build that branch.
    1. A success build will be deployed as the last step of the process.  Therefore, certain deployment permissions need to be granted to the service account used to run the build process.  In order to do so, perform the following steps:
        1. Use Console's main menu to navigate to IAM & admin (under PRODUCTS category), or click [here](https://console.cloud.google.com/iam-admin/iam).
        1. You should be on the main IAM page, where "Permissions for project" are displayed, "View By:" is set to MEMBERS, and all service accounts are listed below.  If not, click the IAM menu item on the left hand side.
        1. Find the service account that ends with "@cloudbuild.gserviceaccount.com".  This is the service account used to build and deploy.
        1. Use the edit (pencil) icon on the far right end to edit the permissions of this service account.
        1. Click "ADD ANOTHER ROLE" to add the following roles: "App Engine Deployer" and "App Engine Service Admin".
        1. Click Save.
	
1. Prepare for Application Authentication
    1. Go back to the GCP Console and use the main menu to navigate to "API & Services" and then "OAuth consent screen".
    1. Give an Application name that is short but accurately reflects the application, such as AHOPE-data-collection.
    1. On the same screen, you can optionally upload an organization logo.
    1. On the same screen, under "Authorized domains", enter _${Project-ID}_.appspot.com, where _${Project-ID}_ should be replaced by your GCP Project ID.
    1. On the same screen, under "Application Homepage link", enter https://_${Project-ID}_.appspot.com, where _${Project-ID}_ should be replaced by your GCP Project ID.  Then click the blue "Save" button at the bottom.
    1. The next page should be "Credentials" and you should see a blue "Create credentials" button.  If not, navigate to this URL (https://console.cloud.google.com/apis/credentials) or click on the "Credentials" link at the same level as "OAuth consent screen".
    1. Click on the blue "Create Credentials" and select "OAuth client ID".
    1. Select "Web application" under Application type.  Then,
    1. Give a proper name (such as ahope-web-client, but any name works since it will not be referenced anywhere else), and add https://_${Project-ID}_.appspot.com to the "Authorized JavaScript origins".
    1. Click Create.  In the window that pops up next, copy the client ID and client secret.

1. Update source files with the settings and credentials we have created so far.  In this step, you are expected to use a GIT client tool to perform cloning, commit, and push.  You also need a text editor to update files.
    1. Use a GIT tool to clone the keep-ahope repository to your local directory (Mac/Windows/Linux).
    1. Use a text editor to open src/app.js file, and replace "https://keep-ahope.appspot.com" with the URL to your project URL.  It should be in the form of "https://_${Project-ID}_.appspot.com", where _${Project-ID}_ should be replaced with the project ID.
    1. Commit the changes and push the commit to the github repo.
    1. Use a GIT tool to clone the keep-ahope-gcp repository to your local directory.
    1. Use a text editor to open cloudbuild.yaml file, and replace "https://github.com/evandana/keep-ahope" with the URL to your keep-ahope repository.  It should be in the form of "https://github.com/${your_github_user_name}/keep-ahope", where _${your_github_user_name}_ should be replaced with your github account username.
    1. On the same line, replace "develop" with a proper branch name, such as "master".  If you are not sure, consult a GE volunteer.  Save the file.
    1. Use the text editor to open app.standard.yaml file, on the line "cloud_sql_instances", replace "keep-ahope:us-east1:ahope-postgres-dev" with the cloud SQL instance's "Instance connection name", which is the concatenation of project-id, Cloud SQL region name, and instance ID.  Save and exit.
    1. Use the text editor to open config.yaml file, and update the followings:
        1. PROJECT_ID: use the GCP project id.
        1. CLOUDSQL_REGION: use the Cloud SQL region selected, such as us-east1
        1. CLOUDSQL_INSTANCE_ID: the Cloud SQL instance ID
        1. DATABASE_CREDENTIALS: this is in the form of "postgres:_${default_user_password}_", where _${default_user_password}_ is the default user password you selected when you created the Cloud SQL instance.
        1. DATABASE_NAME: name of the database created inside Cloud SQL instance.
        1. OAUTH_CLIENT_ID: the OAuth Client ID you created under "APIs and Services".  It should end with "apps.googleusercontent.com".
        1. DASHBOARD_SETTINGS: Optionally, you can choose a new password for Administrator's Dashboard (also known as Data Dashboard).  You need to hash the password using bcrypt algorithm (this online calculator https://www.dailycred.com/article/bcrypt-calculator may be used, or for the best security find and use an offline calculator), and update the _pass_ field under _users_ with the resultant hash.  This is also how you would regain access to the Administrator's Dashboard if you forget the password.
    1. Commit the changes and push the commit to the github repo.  Now the trigger should start building and deploying the application.

1. Deployment should be ready.  Go to https://_${Project-ID}_.appspot.com to confirm.  At this point, you can see the UI, and if you attempt to log in, you will be directed to go to a Google Sign-in page to sign in.  However, you will not be able to do anything beyond, due to built-in data security rules.  Consult the Administration Guide for accessing an administrative dashboard and granting or modifying user permissions.
***
