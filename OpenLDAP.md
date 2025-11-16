# How to Install Redmine with OpenLDAP Integration (and a GUI)

Setting this up involves three main components:

1.  **OpenLDAP**: The central server that stores your usernames and passwords.
2.  **A GUI Tool (like `phpLDAPadmin`)**: A web-based application you'll use to add, remove, and manage those users in OpenLDAP.
3.  **Redmine**: Your project management tool, which you'll configure to check logins against your OpenLDAP server.

This guide uses **Debian** as the server example, as it's a very common and straightforward setup.

---

### 🏛️ Install OpenLDAP and phpLDAPadmin (The Server & GUI)

First, you need to set up the central directory and the graphical tool to manage it.

1.  **Install the Packages**:
    Log in to your server via SSH and run the following commands to install the OpenLDAP server (`slapd`), helper tools (`ldap-utils`), and the GUI (`phpldapadmin`).

    ```bash
    sudo apt update
    sudo apt install slapd ldap-utils phpldapadmin
    ```

2.  **Configure OpenLDAP**:
    During the `slapd` installation, you will be prompted to enter an **administrator password**. This is the master password for your LDAP server. **Do not forget this password.**

    After the installation, let's re-configure the basic settings:
    ```bash
    sudo dpkg-reconfigure slapd
    ```
    This will launch a text-based wizard. Here are the most important questions and recommended answers:
    * **Omit OpenLDAP server configuration?** -> **No**
    * **DNS domain name?** -> This is crucial. It creates your "Base DN" (Base Distinguished Name). If your company is `example.com`, you can enter `example.com`. This will create a Base DN of `dc=redmine,dc=com`.
    * **Organization name?** -> Enter your organization's name (e.g., `Example Inc`).
    * **Administrator password?** -> Re-enter the master password you created during installation.
    * **Database backend?** -> **MDB** is the modern default.
    * **Remove the database when slapd is purged?** -> **No**

3.  **Configure phpLDAPadmin (The GUI)**:
    Now, you need to tell the `phpLDAPadmin` web interface how to find your LDAP server (even though it's on the same machine) and what your Base DN is.

    * Edit the configuration file:
        ```bash
        sudo nano /etc/phpldapadmin/config.php
        ```
    * Find the line that starts with `$servers->setValue('server','base',array...` and set it to the Base DN you just created.
        ```php
        // Replace 'dc=example,dc=com' with what you set up
        $servers->setValue('server','base',array('dc=redmine,dc=com'));
        ```
    * Find the line `$servers->setValue('login','bind_id',...` and configure your admin login. This tells `phpLDAPadmin` what to use as the admin username.
        ```php
        // Replace 'dc=example,dc=com' with your Base DN
        $servers->setValue('login','bind_id','cn=admin,dc=redmine,dc=com');
        ```
    * Save the file (Ctrl+O, Enter) and exit (Ctrl+X).

4.  **Access Your GUI**:
    You can now access the web interface by going to `http://your-server-ip/phpldapadmin`.

    * Click "Login" on the left.
    * Your "Login DN" should be pre-filled: `cn=admin,dc=redmine,dc=com`
    * Enter the LDAP **administrator password** you created in step 2.

---

### 👥 Create Users and Groups via the GUI

Now that you're logged into `phpLDAPadmin`, you need to create the "folders" (Organizational Units or OUs) to store your users and groups.

1.  **Create an OU for Users**:
    * In the left-hand tree, click on your Base DN (`dc=redmine,dc=com`).
    * Click "**Create a child entry**".
    * Select the "**Generic: Organizational Unit**" template.
    * For "ou", type `users` and click "**Create Object**".
    * Click "**Commit**" on the next page.

2.  **Create an OU for Groups**:
    * Repeat the process above, but name the OU `groups`.
    * You should now see `ou=users` and `ou=groups` in the tree on the left.

3.  **Create Group**
    * Click on 'ou=groups' entry in the tree.
    * Click "**Create a child entry**".
    * Select the "**Generic: Posix Group**" template.
    * Fill out the form:
        * **Group**: Group Name (`redmine`)
    * Click "**Create Object**", then "**Commit**".

4.  **Create Your First User**:
    * Click on your new `ou=users` entry in the tree.
    * Click "**Create a child entry**".
    * Select the "**Generic: User Account**" template.
    * Fill out the form. The most important fields are:
        * **Common Name (cn)**: Their full name (e.g., `Jane Doe`).
        * **User ID (uid)**: This is what they will **log in with** (e.g., `jdoe`).
        * **GID Number**: Click the dropdown and select `users`.
        * **Last Name (sn)**: `Doe`
        * **Password**: Set a password for the user.
    * Click "**Create Object**", then "**Commit**".

You now have a user (`jdoe`) stored in your central OpenLDAP directory.

---

## ⚙️ Configure Redmine to Use OpenLDAP

The final step is to tell Redmine (which I assume you have installed) to use this new OpenLDAP server for authentication.

1.  Log into Redmine as an administrator.
2.  Go to **Administration** -> **LDAP authentication**.
3.  Click "**New authentication mode**".
4.  Fill out the form with the information from your OpenLDAP server.

#### General Settings
* **Name**: `My Company LDAP` (or anything you want)
* **Host**: `<server-ip>`
* **Port**: `389`
* **Base DN**: `dc=redmine,dc=com` (Use the one you created)
* **On-the-fly user creation**: **Check this box.** This is the magic part. It automatically creates a Redmine profile for a user the first time they successfully log in.

#### Attributes (Tell Redmine what to call things)
* **Login attribute**: `uid` (This is the "User ID" you set, like `jdoe`)
* **Firstname attribute**: `givenName` (This is the `First Name` field)
* **Lastname attribute**: `sn` (This is the `Last Name` field)
* **Email attribute**: `mail` (You may need to add this attribute in `phpLDAPadmin` when creating users)

Click "**Create**".

### ✅ Test the Integration

You're all set! To test it:

1.  Log out of your Redmine admin account.
2.  On the Redmine login page, enter the username (`jdoe`) and password you created in `phpLDAPadmin`.
3.  If it works, you will be logged into Redmine as "Jane Doe". Redmine will have automatically created a new account for this user, pulling their name and email directly from your LDAP server.

You now have a single, central place (`phpLDAPadmin`) to manage all your users.