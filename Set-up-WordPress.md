# Setting up WordPress for a NOG

For all the following procedures we start with:

- Log in to [admin.nogalliance.org](https://admin.nogalliance.org)
- In the top menu select "Sites"

# Create a website

- In the left menu select "Website"
- Click the green button "Add new website"
- Select the Client account of the NOG
- **Do not change the IP addresses**
- Enter the domain name (for example `ug.nog.community`)
- If the `www` subdomain exists leave the Auto-Subdomain, otherwise change it to "None"
- Enable "Let's Encrypt SSL"
- Save

Now wait a while until the website is created and the SSL certificate has been created. Test this by opening `http://<domain>` in your browser. When that works and shows a welcome page also try `https://<domain>` and check that SSL works. Sometimes ISPConfig fails when creating the SSL certificate. When that happens:

- In the left menu select "Website"
- Select the website from the list
- Enable "Let's Encrypt SSL" again (the failure will have turned it off)
- Save

Now that http and https both work let's make sure that we always use https:

- In the left menu select "Website"
- Select the website from the list
- Click on the "Redirect" tab
- Enable "Rewrite HTTP to HTTPS"
- Save

# Create a database user

WordPress needs a database, and to create a database we first need to create a user that will own the database:

- In the left menu select "Database Users"
- Click the green button "Add new user"
- Select the Client account of the NOG
- As database user enter "wp"
- Set or generate a password for that username

The username is automatically prefixed with "c00" where `00` is the ID of the client. You can double-check that ID by selecting top menu "Client". The list of clients will show the ID.

# Create a database

- In the left menu select "Databases"
- Click the green button "Add new Database"
- Select the site you created for the NOG
- As database name enter "wp"
- Select the "Database user" you just created
- Change the "Database charset" to "UTF8MB4"
- Save
