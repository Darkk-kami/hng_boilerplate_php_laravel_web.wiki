# Overview
This section covers setting up a Laravel application on an Ubuntu server. These processes were taken to ensure that the application functions properly and securely. The instructions below will walk you through the process, including installing required software, configuring environment files, and preparing for various deployment environments (development, staging, and production).

# Configurations

## Install PHP-FPM
PHP-FPM (FastCGI Process Manager) is PHP's FastCGI implementation. It significantly outperforms typical CGI-based approaches.
```
bash
sudo apt install php8.2-fpm
```


