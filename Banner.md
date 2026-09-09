# Banner and Favicon

`scRNAseqApp` supports customization of the **favicon** and **banner** displayed by the application.

The **banner** is the background image displayed on the **Home** page behind the search box. It is shown when the Home page is first loaded and provides the main visual element of the landing page.

## File Requirements

The favicon and banner files must be accessible to the Shiny application. Before they are used by the application, the files are converted to **Base64 data URIs** using the `base64_uri` function.

### Banner

The banner can be any image format supported by the browser. The path to the banner image is provided through the application configuration.

A separate banner can be provided for **[Dark Mode](Darkmode)**. The dark-mode banner must use the same filename as the regular banner, with `_dark` appended to the filename before the file extension.

For example:

```text
banner.png
banner_dark.png
```

The dark-mode banner is loaded automatically using:

```r
darkbanner <- base64_uri(sub('\\.(.*)$', '_dark.\\1', banner))
```

Therefore, if the configured banner is:

```text
banner.png
```

the application will look for:

```text
banner_dark.png
```

The dark-mode banner should be available at the corresponding path and accessible to the Shiny application.

### Favicon

The favicon is also read by the Shiny application and converted to a Base64 data URI using the `base64_uri` function.

The favicon should therefore be stored in a location that is accessible to the Shiny application.

## Recommendations

When customizing the banner, it is recommended to provide both a **light-mode banner** and a **dark-mode banner**. The two images should be designed to provide sufficient contrast with the search box and other text displayed on the Home page.

For best results, test both the light and dark modes after customizing the banner and favicon.
