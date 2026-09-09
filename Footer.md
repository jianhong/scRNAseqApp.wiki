# Footer

The footer is displayed at the bottom of the application and can be customized to provide information such as the copyright year, application name, maintainer, institution, or contact information.

## Default Footer

By default, `scRNAseqApp` uses the following footer:

```r
footer = tagList(
    HTML("&copy;"),
    "2024 -",
    format(Sys.Date(), "%Y"),
    "jianhong@morgridge"
)
```

This produces a footer similar to:

> © 2024 - 2026 jianhong@morgridge

The current year is generated automatically using `Sys.Date()`, so the footer does not need to be updated manually each year.

## Customizing the Footer

Changing the footer is encouraged. The footer can contain plain text, HTML elements, links, or other Shiny UI components.

### Simple Text

For example:

```r
footer = "© 2024 - 2026 My Research Lab"
```

### Copyright and Contact Information

A footer can include both copyright information and a contact email:

```r
footer = tagList(
    HTML("&copy;"),
    "2024 -",
    format(Sys.Date(), "%Y"),
    "My Research Lab | contact@example.org"
)
```

### Application Name and Institution

For example:

```r
footer = tagList(
    HTML("&copy;"),
    format(Sys.Date(), "%Y"),
    "scRNAseqApp | Morgridge Institute for Research"
)
```

### Including a Link

HTML can be used to provide clickable links:

```r
footer = tagList(
    HTML("&copy;"),
    format(Sys.Date(), "%Y"),
    "scRNAseqApp | ",
    tags$a(
        href = "https://scr.morgridge.org/",
        target = "_blank",
        "SCR Portal"
    )
)
```

### Dynamic Copyright Year

For applications that will be maintained for many years, it is recommended to generate the current year dynamically:

```r
footer = tagList(
    HTML("&copy;"),
    "2024 -",
    format(Sys.Date(), "%Y"),
    "My Research Lab"
)
```

This automatically updates the ending year each time the application is run.

## Custom Footer Design

The footer can also contain multiple HTML elements, allowing you to create a more structured footer. For example:

```r
footer = tagList(
    HTML("&copy; 2024 - "),
    format(Sys.Date(), "%Y"),
    " | scRNAseqApp | ",
    tags$a(
        href = "https://github.com/",
        target = "_blank",
        "GitHub"
    ),
    " | ",
    tags$a(
        href = "mailto:contact@example.org",
        "Contact"
    )
)
```

The exact content and design of the footer are application-specific. When customizing the footer, keep it concise and ensure that any links or contact information are appropriate for the application.
