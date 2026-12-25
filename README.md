# ONLYOFFICE DocSpace plugin for WordPress

This plugin enables users to access ONLYOFFICE Apps, a room-based collaborative environment, from [WordPress](https://wordpress.org/), as well as add ONLYOFFICE rooms and files to the WordPress pages.

## Top features ⭐

- Seamless connection to ONLYOFFICE
- Login to ONLYOFFICE directly from WordPress
- Export WordPress users into ONLYOFFICE (with automatic account creation)
- Auto-group and manage WordPress users in a common ONLYOFFICE group
- Embed rooms or files inside WordPress pages using block editor controls
- Support for public, form-filling, and private (collaboration/custom/VDR) rooms
- Supports iframe embedding of the full ONLYOFFICE workspace panel and individual rooms/files
- Smooth file previews and embedded document editing (via ONLYOFFICE)

## Plugin installation and configuration

At first, go to your ONLYOFFICE ([sign in](https://www.onlyoffice.com/signup#login) / [sign up](https://www.onlyoffice.com/signup)) -> **Developer Tools -> Embed SDK**. There, add your WordPress site address to the list of allowed domains.

A WordPress administrator can install the plugin via the Marketplace: [wordpress.com/plugins/onlyoffice-docspace](https://wordpress.com/plugins/onlyoffice-docspace).

If you want to install the plugin via your WordPress administrative dashboard, navigate to the Plugins section and click **Add New**. Then, click **Upload Plugin** and select the zipped plugin.

Once ready, go to the plugin settings and specify the ONLYOFFICE address in the **Connection settings**.

### Log in as ONLYOFFICE Admin

If ONLYOFFICE is successfully connected (as described above), the *Log in as DocSpace Admin* section appears on the Settings page. The ONLYOFFICE admin needs to log in here to perform the following actions:

* export users from WordPress to ONLYOFFICE;
* create a common user group *WordPress Users* in ONLYOFFICE;
* add ONLYOFFICE users to this created group when exporting users, as well as add users to the group who have already linked accounts themselves.

After logging in using the *Log in as DocSpace Admin* option, the **Sign in** button will change to **Sign out**. Clicking this button on behalf of the designated ONLYOFFICE admin will disable any further user management actions (as outlined in the above list). The **Sign out** button is accessible to any user with permissions to the Settings page. For instance, if another ONLYOFFICE admin (admin 2) wishes to perform actions in the plugin on behalf of the initial admin (admin 1), they can unlink admin 1's account in this section. Admin 2 can then log in by entering their credentials in *Log in as DocSpace Admin*.

### User export (Optional)

Once the ONLYOFFICE admin is successfully authorized, an optional **User Export** block becomes available on the Settings page.

Clicking the **Open User List** button will redirect you to the WordPress Users page, where you can export users from WordPress to ONLYOFFICE. These users are exported under the authority of the ONLYOFFICE admin currently logged in via the Settings page. This means that any WordPress administrator can perform the export, as long as the ONLYOFFICE admin is authorized within the plugin settings.

### WordPress Users

The WordPress Users page introduces a *DocSpace Account* column once ONLYOFFICE is connected. This column indicates the connection status between WordPress user accounts and their corresponding ONLYOFFICE accounts. If the column contains a value, it signifies an established connection. Conversely, a dash indicates no connection has been made yet. Once the ONLYOFFICE administrator is authorized, the **Export to DocSpace** action becomes accessible.

**Exporting users from WordPress to ONLYOFFICE**

WordPress administrators have the ability to export users from WordPress to ONLYOFFICE. Exported users will gain seamless login to ONLYOFFICE, with an automatically generated password assigned to them. Their WordPress email address will serve as their login credential in ONLYOFFICE. Once exported, the user is added to the *WordPress Users* group in ONLYOFFICE.

If a WordPress user with an email address already registered in ONLYOFFICE is exported, a notification will appear. In this scenario, the user’s existing ONLYOFFICE credentials, including their password, remain unchanged.

To export a user, the WordPress administrator needs to navigate to the WordPress Users page. They can then select the desired user by checking the corresponding box, choose the **Export to DocSpace** option from the drop-down menu, and click the **Apply** button. The selected user will be successfully added to ONLYOFFICE with the User role.

**Unlinking WordPress-ONLYOFFICE accounts**

To unlink a WordPress account from an ONLYOFFICE account, the WordPress administrator should go to the WordPress Users page and select the checkbox next to the desired user. From the drop-down menu, choose **Unlink DocSpace Account** and click **Apply**. This action will remove the connection between the selected user's WordPress and ONLYOFFICE accounts.

## How to work with ONLYOFFICE within WordPress

### User authorization

If a user already has an ONLYOFFICE account, they can log in using the ONLYOFFICE plugin for WordPress. To proceed, the user should access ONLYOFFICE through the left-hand menu or by opening the file/room selector within the WordPress site builder. An authorization window will then appear, prompting the user to enter their ONLYOFFICE login credentials. Once authorized, the user will automatically be added to the **WordPress Users** group in ONLYOFFICE. Once authorized, the user can seamlessly work within ONLYOFFICE or select the desired room or file using the selectors.

### Logging out of the ONLYOFFICE account

To log out of the ONLYOFFICE account, open ONLYOFFICE from the left-hand menu. Access the context menu next to the user name, then select the Sign out option. This option is available to all ONLYOFFICE users.

### Password recovery

If a user forgets their password or seamless login fails, they can click the *Reset Password* button during the login process. This will open a password reset window. If the entered email is registered in ONLYOFFICE, password reset instructions will be sent to that email address.

### ONLYOFFICE in the left panel

Once the plugin is configured, ONLYOFFICE will become accessible to users with the _upload_files_ capability. This includes standard WordPress roles such as Super Admin, Administrator, Editor, and Author.

Users will gain access to a [fully functional ONLYOFFICE](https://www.onlyoffice.com/rooms), where they can create rooms, invite participants, and collaborate on documents within rooms, based on their assigned permissions. When inviting others to a room using the *Invite users from list* button, only existing ONLYOFFICE users will be displayed.

### Adding a room or file to the WordPress page

When creating a post, you can add the ONLYOFFICE element (block) – room or file.

To add a room, click the **Select room** button, select the desired room and press Select. In the block settings, you can specify the desired width, height, and theme (light/dark) to be displayed on the page.

To add a file, click the **Select file** button, select the desired file from the room and press Save. In the block settings, you can specify the desired width and height to be displayed on the page, as well as the view - a full editor or Embedded.

<p align="center">
  <a href="https://www.onlyoffice.com/office-for-wordpress">
    <img src="https://static-site.onlyoffice.com/public/images/templates/office-for-wordpress/docspace-app/screen2@2x.png" alt="ONLYOFFICE DocSpace for Wordpress" />
  </a>
</p>

### Access rights to a room/file on an ONLYOFFICE page

Access rights to rooms and files on the published ONLYOFFICE pages are defined based on the type of room and the user's assigned permissions within ONLYOFFICE.

* **Collaboration/Custom/VDR rooms** – Access to these rooms and their files is restricted to users who have been explicitly added. Users must be logged in to ONLYOFFICE to view them. Other users will see a placeholder instead.
* **Public/Form Filling rooms** – The content in these rooms is accessible to all users, whether or not they have an ONLYOFFICE account.


### Specifics of the published rooms on WordPress pages

Please note the following specifics for the rooms published on WordPress pages:

- ONLYOFFICE left menu is not avaible;
- Navigation is possible within the added room only;
- If users have the Room admin or Content creator role, they can create new files.

## How the plugin is using the ONLYOFFICE service

The plugin allows working with office files via [ONLYOFFICE](https://www.onlyoffice.com/rooms) and makes the following requests to the service on the backend:

- getting a list of ONLYOFFICE users
- creating a user in ONLYOFFICE using WordPress user data
- getting an ONLYOFFICE user by email
- setting a password for an ONLYOFFICE user
- getting authorization cookies of an ONLYOFFICE user
- getting an ONLYOFFICE file
- getting an ONLYOFFICE folder
- inviting a user to a room

On the frontend, the following ONLYOFFICE elements are inserted:

- file selection control
- room selection control
- file display control
- room display control
- system frame for checking authorization

*Useful resources:*

- [ONLYOFFICE Cloud Terms of use](https://docspace.onlyoffice.com/s/rjBQfkZcVnNmWcF)
- [Privacy Policy](https://www.onlyoffice.com/Privacy)

## Need help or have an idea? 💡

* **✨ Want to know more?** Check out our [product page](https://www.onlyoffice.com/office-for-wordpress) and [YouTube](https://www.youtube.com/watch?v=DjtyCcQk1eg).
* **🐞 Found a bug?** Please report it by creating an [issue](https://github.com/ONLYOFFICE/onlyoffice-docspace-wordpress/issues).
* **👨‍💻 Need help for developers?** Check our [API documentation](https://api.onlyoffice.com).
* **❓ Have a question?** Ask our community and developers on the [ONLYOFFICE Forum](https://community.onlyoffice.com/).

---
<p align="center">
  Made with ❤️ by the <a href="https://www.onlyoffice.com/">ONLYOFFICE Team</a>
</p>