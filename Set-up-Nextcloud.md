# Setting up Nextcloud for a NOG

For all the following procedures we start with:

- Log in to [admin.nogalliance.org](https://admin.nogalliance.org)
- In the top menu select "Sites"

# Create a subdomain

- In the left menu select "Subdomain (Vhost)"
- Click the green button "Add new subdomain"
- As "Hostname" use `cloud`
- Under "Domain" select the domain of the NOG
- As "Web folder" use `cloud`
- As "Auto-Subdomain" select "None"
- Select "Let's Encrypt SSL"
- Save

Now wait a while until the website is created and the SSL certificate has been created. Test this by opening `http://cloud.<domain>` in your browser. When that works and shows a welcome page also try `https://cloud.<domain>` and check that SSL works. Sometimes ISPConfig fails when creating the SSL certificate. When that happens:

- In the left menu select "Subdomain (Vhost)"
- Select the website from the list
- Enable "Let's Encrypt SSL" again (the failure will have turned it off)
- Save

Now that http and https both work let's make sure that we always use https:

- In the left menu select "Subdomain (Vhost)"
- Select the website from the list
- Click on the "Redirect" tab
- Enable "Rewrite HTTP to HTTPS"
- Save
