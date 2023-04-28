# Project Setup
The page gives instructions on how to setup the 2 different environments. One for development and one for production.  

# Table of Contents
>* [Commands](#commands)
>* [Development](#development)
>   * [Commands](#commands)
>   * [MySQL Setup](#mysql-setup)
>   * [.env](.env)
>* [Production](#production)
>   * [Commands](#commands)
>   * [Ngnix](#ngix)
>   * [PM2](#PM2)
>   * [MySQl](#mysql)
>   * [.env](.env)

## Commands

Here is the command to install all the node modules.
* `npm install --force` (Make sure you are in the drury_mirror_portal folder)

## Development

### Commands

Run this command to start the development build.
* `npm run dev`

### MySql Setup

In order for this project to work there must be a MySQL database built with values and running.
* Run the `mirror.sql` file in MySQL workbench and it will build the entire database.
* Rebuild the database
  * Drop the schema in MySQL workbench
  * Rerun the `mirror.sql` file
* Run the `testvalues.sql` file to quickly populate the database

### .env
The .env needs to be put in `/drury_mirror_portal` directory. The file needs to contain these elements below with the correct values.
* NEXTAUTH_URL= `<http://localhost:3000/>`
* NEXT_PUBLIC_API_PATH= `<Leave blank>`
* SENDGRID_API_KEY= `<sendGrid API Key>`
* MYSQL_HOST= `<MySQL HOST IP>`
* MYSQL_USER= `<MySQL USER NAME>`
* MYSQL_PASS= `<MySQL USER PASSWORD>`
* MYSQL_DB= `<MySQL DATABASE NAME>`
* MYSQL_PORT= `<MySQL PORT>`
* MY_ENVIRONMENT= `development`

## Production

### Commands

Run this command to start the production build.
* `npm run build`

### Ngnix

* TODO

### PM2

* TODO

### MySQL

* Login into MySQL server
* TODO

### .env

* NEXTAUTH_URL= `<http://localhost:3000/>`
* NEXT_PUBLIC_API_PATH= `<Leave blank>`
* SENDGRID_API_KEY= `<sendGrid API Key>`
* MYSQL_HOST= `<MySQL HOST IP>`
* MYSQL_USER= `<MySQL USER NAME>`
* MYSQL_PASS= `<MySQL USER PASSWORD>`
* MYSQL_DB= `<MySQL DATABASE NAME>`
* MYSQL_PORT= `<MySQL PORT>`
* MY_ENVIRONMENT= `production`