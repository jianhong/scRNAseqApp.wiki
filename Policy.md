# Privacy Policy

A summary of the **Privacy Policy** is displayed at the bottom of the scRNAseqApp welcome screen when the application starts. The summary is loaded from the configured `default_policy`.

Users can click the **`DETAILS`** button to open the full Privacy Policy page.

## Policy Summary

The short version of the Privacy Policy is stored in:

```r
.globals$default_policy
```

By default, the policy summary is:

> This app uses your browser's local storage to save your preferences on your device.

The policy summary can be customized through the [Configuration](Configuration) settings.

## Policy Page Location

The full Privacy Policy is loaded from the file specified by:

```r
file.path(.globals$datafolder, .globals$policy)
```

By default, the policy file is:

```text
policy.md
```

Therefore, the application expects the default policy file to be located at:

```text
<DATA_FOLDER>/policy.md
```

The location of the policy page can be changed through the [Configuration](Configuration) settings.

## Default Policy

scRNAseqApp includes a default Privacy Policy that is packaged with the application. The default policy file can be found at:

```r
system.file(
    "assets",
    "policy",
    "policy.md",
    package = "scRNAseqApp"
)
```

This packaged policy is used as the default content when no customized policy file is provided.

## Third-Party Services

If your App integrates with or uses any **third-party service**, the Privacy Policy should be updated to describe the service and its potential handling of user data.

Additional information should be provided whenever a third-party service:

* Collects, processes, or stores user information
* Receives data from the application
* Uses cookies, local storage, analytics, or similar technologies
* Processes IP addresses or other technical information
* Provides external authentication or other user-identification services
* Transfers data outside the server or hosting environment

The Privacy Policy should clearly identify:

1. **The third-party service** being used
2. **Why the service is used**
3. **What information or data may be shared**
4. **How the information is processed or stored**
5. **Whether the service uses cookies or similar technologies**
6. **A link to the third party's privacy policy**, when applicable

For example:

> This APP uses **[Third-Party Service]** to provide [description of functionality]. Information required to provide this functionality may be transmitted to the third-party service. Please refer to [Third-Party Service]'s Privacy Policy for additional information about how data is collected, processed, and stored.

### Important

Whenever a new third-party service is added to scRNAseqApp, review and update the Privacy Policy **before deploying the updated application**. The policy should accurately reflect any new data collection, processing, storage, or sharing introduced by the service.
