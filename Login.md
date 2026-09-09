# Login System

The application login system is powered by the [`shinymanager`](https://datastorm-open.github.io/shinymanager/) R package. `shinymanager` provides authentication and access-control functionality for Shiny applications, including user login, password management, and session authentication.

## Login

When authentication is enabled, users must log in before accessing the application.

The login page requires:

* **Username**
* **Password**

The root username and password are set when the application is initialized using the `scInit` function. By default, the root username is `admin` and the password is `scRNAseqApp`.

After successful authentication, users are granted access to the application. If the credentials are invalid, the user remains on the login page and an authentication error is displayed.

## User Accounts

User accounts are managed through the `shinymanager` authentication system. Each account can have:

* A unique **username**
* A **password**
* A **user role** — Admin or non-Admin
* **Privileges** — Control access to private datasets

The exact account information and authentication configuration depend on the `scInit` setup.

## Authentication

The application uses `shinymanager` to protect the Shiny application and establish an authenticated session.

Conceptually, the authentication process is:

1. The user opens the application.
2. `shinymanager` checks whether authentication is required.
3. The login page is displayed.
4. The user enters their username and password.
5. `shinymanager` validates the credentials.
6. If authentication succeeds, the application UI becomes available.
7. The authenticated session can be used by the application to identify the current user and apply user-specific access rules.

## User-Specific Access

The authenticated username can be used by the application to provide user-specific functionality.

For example, the application can use the logged-in user's identity to:

* Provide access to **private datasets**.
* Restrict certain functionality to authorized users, such as adding additional cell information or downloading lasso-selected regions.

This allows the application to support both **public** and **private** resources while using the same authentication system.

## Session Management

Authentication is maintained for the duration of the user's Shiny session. The application can access the authenticated user's information through the `shinymanager` authentication object.

For security, an inactive session will expire after **30 minutes** by default. It can be changed by 'timeout' parameter in 'scRNAseqApp' function.

When the user logs out or the session expires, access to authenticated resources is terminated.

## Credential Storage

`scRNAseqApp` stores and validates user credentials using a **SQLite table**. A **passphrase** can be specified when running the `scInit` function to protect the credential database.

## Privileges

The **Privileges** management UI allows an Admin user to control access to private datasets.

A dataset is designated as private by placing a `LOCKER` file in the dataset's subfolder. The `LOCKER` file can be created through the **Edit Data** tab by selecting the **Require privilege for the data** checkbox.

### Managing Dataset Privileges

In the **Privileges** tab:

1. Click a user row to open the privilege management dialog.
2. All datasets protected by a `LOCKER` file are displayed as available private datasets.
3. Select the datasets that the user should be allowed to access.
4. Click **Save Change** to save the updated privileges.

Only users who have been granted the corresponding privilege can access the selected private datasets.

## Edit Data

The **Edit Data** tab allows Admin users to manage the configuration and access settings for a dataset.

Admin users can:

* Adjust the **Title** of the dataset.
* Configure the availability of individual **cell information** fields.
* Change the default settings for the dataset, such as default genes and dimension reductions.
* Change the **reference** associated with the dataset.

### Token-Based Access

Admin users can enable the **Use token to access the data** option to generate a token that allows access to a private dataset without logging in.

The dataset can then be accessed using:

```text
your.scRNAseqApp.url/?token=THE_RANDOM_TOKEN
```

The token provides an alternative way to grant access to a private dataset without requiring the user to have an account.

### Making a Dataset Private

The **Require privilege for the data** checkbox controls whether a dataset is protected by a `LOCKER` file:

* **Checked** — Adds a `LOCKER` file and makes the dataset private.
* **Unchecked** — Removes the `LOCKER` file and makes the dataset publicly accessible.

After making the desired changes, click **Apply Change** to save the configuration.

### Delete and Rollback

Clicking **Delete** permanently removes the selected dataset.

The **Rollback** button attempts to restore the dataset to its previous state. Because rollback depends on the availability of the previous dataset state, it **may not always be successful**.

## References

* [`shinymanager` documentation](https://datastorm-open.github.io/shinymanager/)
* [`shinymanager` on CRAN](https://cran.r-project.org/package=shinymanager)
