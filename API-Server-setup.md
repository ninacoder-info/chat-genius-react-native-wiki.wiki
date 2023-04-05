Automatic installation
======================

*   Because all apps now require a secure connection, it is necessary to install your API on a real domain or subdomain that has SSL enabled.

Check out the installation video: [https://youtu.be/GXV1KwFa15w](https://youtu.be/GXV1KwFa15w) Installation via cPanel: [https://youtu.be/C3BH8AaJ2u4](https://youtu.be/C3BH8AaJ2u4)

Follow the steps below to install the script:

*   **Step 1:** Extract the downloaded archive package and upload the "Script" folder to your hosting. Rename the Script directory to your desired name before uploading.

Requirements:

*   **Step 2:** Create a database

Create a database for AI Engine using your server control panel. Alternatively, you can use phpMyAdmin if it is available on your server.

*   **Step 3:** Run the installation wizard

Go to your website address, and you will see an installation wizard.

rustCopy code

    `Note (not applicable for cPanel users): Configure your web server's document/web root to be the public directory.`

bashCopy code

    `Note for nginx users: Directories within the storage (storage/framework/views, storage/logs) and the bootstrap/cache directories should be writable by your web server, or the application will not run.`

Admin panel
-----------

To access the admin panel, add /admin after your website address. For example, if your website address is "[www.example.com](http://www.example.com)", then your admin panel is located at "[www.example.com/admin](http://www.example.com/admin)".