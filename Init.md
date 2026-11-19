# Server Initialization

This document describes how to initialize a server for running **scRNAseqApp**.

The instructions are intended for a Linux server running a Shiny application. The exact commands may need to be adjusted depending on the operating system, R version, and server configuration.

## 1. System Requirements

Recommended server environment:

* Shiny Server
* Required libraries for scRNAseqApp packages
* Sufficient memory and storage for the single-cell datasets

For large single-cell datasets, server memory is particularly important.

## 2. Create a Shiny Server

Shiny Server is a server program that makes [Shiny](https://rstudio.com/shiny) applications available over the web.

Shiny Server can be run on Linux servers with explicit support for Ubuntu 14.04 or greater (64 bit) and CentOS/RHEL 6 (64 bit) or greater. If you are using one of these distributions, please download the pre-packaged installers from RStudio:

> [Download Shiny Server Installers](https://www.rstudio.com/products/shiny/shiny-server/). 

## 3. Install scRNAseqApp

Please refer [Installation section](Installation). Please note that the installation must be available for shiny server user. The simplist method is that install the package in the server as root user.

## 4. Init scRNAseqApp

In a R session run scInit() after load the scRNAseqApp library.

  ⚠️ **Warning:** Please change the default root user name and password when you init the app!

```r
library(scRNAseqApp)
## If the shiny server root folder is /srv/shiny-server/
## and make sure the folder are writable for current R session
pulish_folder="/srv/shiny-server/"
scInit(app_path=pulish_folder, password="aSafePWD")
```

This sets up the required directory structure, database, and configuration files.
A typical app directory looks like:

```
MyApp/
├── data/                  # Stored datasets
├── db/
│   ├── database.sqlite    # User/app database
│   ├── counter.tsv        # Usage tracking
|── www/
│   └── ...                # Static app assets
└── app.R
```

Note: When deploying, ensure the `db/`, `data/` and `www/` directory and database files are writable by the Shiny server user.

You can mount the data folder to a network storage if you have large datasets.

## 5. Quick Health Check

After initialization, run:

```bash
systemctl status shiny-server
```

Then verify that R can load the package:

```bash
R -e 'library(scRNAseqApp); packageVersion("scRNAseqApp")'
```

Finally, open:

```text
http://SERVER_ADDRESS:3838/
```

If you are using a subfold for the App such as `scRNAseqApp`
```text
http://SERVER_ADDRESS:3838/scRNAseqApp/
```

By default, the shiny server port is 3838. You may want to change the port according your server setting.

If all three checks succeed, the basic server installation is complete.

## 6. Configure the Application

Please refer [Configuration section](Configuration)).

## 7. Prepare Data

Refer [Create dataset](CreateData) to create a dedicated directory for each dataset.

Organize datasets in the data folder.

For example:

```text
/data/
├── scRNAseqDataset1/
├── scRNAseqDataset2/
├── scATACseqDatasetN/
├── spatialDatasetN/
├── .../
└── scMultiomeDatasetN/
```


## 8. Check Logs

If the application fails to start, check the Shiny Server logs:

```bash
sudo journalctl -u shiny-server
```

Application logs are typically located under:

```text
/var/log/shiny-server/
```

You can monitor the log in real time:

```bash
sudo tail -f /var/log/shiny-server/*.log
```

## 9. Updating scRNAseqApp

Before updating the application, consider backing up the configuration and data.

Update the package:

```r
remotes::install_github("jianhong/scRNAseqApp") ## from github
```

Or

```r
BiocManager::install("scRNAseqApp") ## from Bioconductor
```

## 10. Recommended Directory Structure

A production server can use the following structure:

```text
/srv/
└── shiny-server/
    ├── app.R
    ├── db/
    ├── www/
    ├── config/
    └── data/
        ├── datasets/
        └── ...

/var/log/
└── shiny-server/
```

## 11. Production Considerations

For a production deployment, consider (all optional):

* HTTPS/SSL
* Reverse proxy such as Nginx, please forward the `X_Forward_For`
* Authentication if the application is not public
* Firewall configuration
* Regular backups
* Disk-space monitoring
* Memory monitoring
* Shiny Server worker configuration
* Application logging
* Version control
* Dataset versioning

Large single-cell datasets can consume substantial memory. Monitor server resources when multiple users access the application simultaneously.

## 12. Splash screen

Please refer [Splash Screen](Splashscreen)

## 13. Privacy Policy

Please refer [Policy Page](Policy)
