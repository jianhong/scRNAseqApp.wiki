# Splash Screen

The **Splash Screen** is displayed when scRNAseqApp starts. Its content is loaded from the configured welcome page.

## Welcome Page Location

The welcome page is located at:

```r
file.path(.globals$datafolder, .globals$welcomepage)
```

By default, the welcome page is:

```text
welcome.md
```

Therefore, the application expects the default welcome page to be located at:

```text
<DATA_FOLDER>/welcome.md
```

The location of the welcome page can be changed through the [Configuration](Configuration) settings.

## Creating Slides

The `welcome.md` file is divided into multiple slides using the following marker:

```text
^### 
```

Each `###` heading starts a new slide.

For example:

```markdown
### Welcome to scRNAseqApp

This is the first slide.

### Getting Started

This is the second slide.

### Features

This is the third slide.

### Contact

This is the fourth slide.
```

In this example, the application generates four slides.

> **Note:** The `### ` marker is used to split the Markdown file into slides. Make sure there is a space after `###`.

## Markdown to HTML Conversion

Each slide is independently converted from Markdown to HTML using:

```r
markdown::markdownToHTML()
```

This allows you to use standard Markdown formatting in the welcome page.

For example:

```markdown
### Getting Started

Welcome to **scRNAseqApp**.

You can explore:

- Single-cell datasets
- Cell populations
- Gene expression
- Dimensionality reduction

[Learn more](https://github.com/jianhong/scRNAseqApp/wiki)
```

The Markdown content is converted to HTML before being displayed in the Splash Screen.

## Changing the Welcome Page

To use a different welcome page, change the `welcomepage` setting in the application configuration.

For example:

```text
welcomepage: my_welcome.md
```

The application will then load:

```r
file.path(.globals$datafolder, "my_welcome.md")
```

See [Configuration](Configuration) for more information about application configuration.

## Re-display the Welcome Page After an Update

Users can click the **`Do Not Show Again`** button to prevent the Welcome Page from being displayed on subsequent visits.

However, when the content of the Welcome Page is updated, scRNAseqApp automatically detects the change by comparing the file's modification time. If the welcome page has been modified since it was last viewed, the application will display the updated Welcome Page again.


## Summary

The Splash Screen workflow is:

```text
welcomepage
     │
     ▼
Read Markdown file
     │
     ▼
Split by "^### "
     │
     ▼
Individual slides
     │
     ▼
markdown::markdownToHTML()
     │
     ▼
HTML slides
     │
     ▼
Splash Screen
```
