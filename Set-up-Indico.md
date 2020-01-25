# Setting up Indico for a NOG

Indico can't be configured through the ISPConfig admin panel. This needs to be done using SSH. In the following examples replace `<name>` with the name of the NOG (for example `ugnog`). By using the same name consistently we make sysadmin work a lot easier:

```sh
# Log in to the server
ssh indico.nogalliance.org

# Create a database
sudo -u postgres psql
postgres=# CREATE USER <name> WITH PASSWORD 'secret';
postgres=# CREATE DATABASE <name> WITH OWNER <name>;
postgres=# \q

# Create Indico settings
sudo -u indico -i

# Create the necessary directory structure
cp -av _tpl <name>
cd etc

# Find available redis database IDs
grep redis:// *.conf
# Look at the IDs, determine which is the highest, and use one higher than that for the new NOG

# Use _tpl.conf for Indico with its own user database
# Use _tpl_oauth.conf when linking Indico to the WordPress users
cp _tpl_oauth.conf <name>.conf
vi <name>.conf
```

Now edit the configuration and replace all the `<xyz>` placeholders with the real setting. Use the database user and password you just created, and change `<secret>` to a long string of random characters. Don't leave any of the `<>` placeholders!

