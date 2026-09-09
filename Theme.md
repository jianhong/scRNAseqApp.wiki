# Theme

`scRNAseqApp` uses [`bslib`](https://rstudio.github.io/bslib/) to control the visual theme of the application. The default theme is:

```r
bs_theme(bootswatch = "lumen")
```

The application theme must be a valid **`bs_theme` object**.

## Default Theme

If no custom theme is specified, `scRNAseqApp` uses the **Lumen** Bootswatch theme:

```r
bs_theme(bootswatch = "lumen")
```

The theme controls the overall appearance of the application, including the navigation bar, buttons, panels, inputs, tables, and other UI components.

## Choosing a Theme

`scRNAseqApp` supports the Bootswatch themes available through `bslib`. For example:

```r
bs_theme(bootswatch = "cerulean")
```

Other available Bootswatch themes include:

* `cerulean`
* `cosmo`
* `cyborg`
* `darkly`
* `flatly`
* `journal`
* `litera`
* `lumen`
* `lux`
* `materia`
* `minty`
* `morph`
* `pulse`
* `quartz`
* `sandstone`
* `simplex`
* `sketchy`
* `slate`
* `solar`
* `spacelab`
* `superhero`
* `united`
* `vapor`
* `yeti`
* `zephyr`

For more information about the available Bootswatch themes and `bslib` customization options, please refer to the [`bslib` documentation](https://rstudio.github.io/bslib/).

## Testing Themes

When developing an application, you can use the **`use_bs_themer`** option in `scRNAseqApp` to interactively test and customize the application's theme.

For example:

```r
scRNAseqApp(
    ...,
    theme = bs_theme(bootswatch = 'lumen'),
    use_bs_themer = TRUE
)
```

When `use_bs_themer` is enabled, the **bslib theme editor** is available in the application. This allows you to interactively experiment with different themes and theme settings and immediately see their effects on the application.

This is particularly useful when developing a new application or selecting an appropriate theme.

## Publishing the Application

After the theme has been selected and the application is ready for deployment, **`use_bs_themer` should be turned off**.

For a published application, use:

```r
scRNAseqApp(
    ...,
    use_bs_themer = FALSE
)
```

The theme selected for the application should be specified through the application's configuration rather than relying on the interactive theme editor.

> **Important:** `use_bs_themer` is intended for **development and theme testing**. It should be disabled for a production or publicly deployed application.

## Configuration

The application's theme can be configured using the `theme` parameter in `scRNAseqApp` function or  by [configuration file](Configuration).

For example in **DCF configuration file**:

```text
theme: bs_theme(bootswatch = "lumen")
```

The value is evaluated as an R expression and must produce a valid `bs_theme` object.

For example:

```text
theme: bs_theme(bootswatch = "darkly")
```

or:

```text
theme: bs_theme(bootswatch = "cosmo")
```

This allows the application administrator to select the desired visual theme without modifying the application source code.

## Custom Themes

Because the configuration value is evaluated as an R expression, a `bs_theme` can also be customized beyond simply selecting a Bootswatch theme.

For example:

```r
bs_theme(
    bootswatch = "lumen",
    primary = "#2C3E50",
    base_font = font_google("Roboto")
)
```

Any custom theme should be tested thoroughly with the application before deployment to ensure that all application components remain readable and visually consistent.

### Potential Conflict with Dark Mode

The application also provides a **Dark Mode** toggle that allows users to switch between light and dark display modes. The functionality of this toggle depends on the selected `bs_theme`.

If the selected theme supports dark mode, the **Dark Mode** toggle will work as expected. However, some custom themes may not provide appropriate dark-mode support. In such cases, switching to Dark Mode may have limited or unexpected effects, and some UI components may not change correctly.

When customizing the application theme, please **consider its compatibility with Dark Mode** and test both light and dark modes before deploying the application.

> **Important:** Always test the customized theme with the application's **Dark Mode** toggle to ensure that all UI components and visualization panels remain readable and consistent in both modes.

## Recommended Workflow

A typical workflow for selecting a theme is:

1. Start the application with `use_bs_themer = TRUE`.
2. Use the theme editor to explore different themes and customize the appearance.
3. Select the theme that works best for the application.
4. Record the selected theme in the application configuration.
5. Set `use_bs_themer = FALSE`.
6. Deploy the application.

This workflow separates **theme development and experimentation** from the **production application**, helping ensure that the published application has a stable and consistent appearance.

