# Login

When authentication is enabled, users must log in before accessing the private dataset.

The login page requires:

* **Username**
* **Password**

After successful authentication, users are granted access to the application. If the credentials are invalid, the user remains on the login page and an authentication error is displayed.

## User-Specific Access

The authenticated username can be used by the application to provide user-specific functionality.

For example, the application can use the logged-in user's identity to:

* Provide access to **private datasets**.
* Restrict certain functionality to authorized users, such as adding additional cell information or downloading lasso-selected regions.

This allows the application to support both **public** and **private** resources while using the same authentication system.

## Session Management

Authentication is maintained for the duration of the user's Shiny session. The application can access the authenticated user's information through the `shinymanager` authentication object.

For security, an inactive session will expire after **30 minutes** by default. It can be changed during the initialize of the application.

When the user logs out or the session expires, access to authenticated resources is terminated.


