## Requirements

* PHP 7.2 or above
* NodeJS 10 or above
* [Composer](https://getcomposer.org/) 1.9 or above

### Optional:
* A [Campaign Monitor](https://www.campaignmonitor.com/) API Key and List ID for the [[Email Service Integration]]
* A [USPS](https://www.usps.com/business/web-tools-apis/welcome.htm) username/password for [[Postal Address Verification]]
* If your server does not support sending outbound emails, SMTP credentials for a server that does (consider using a service like [Mandrill](https://mandrill.com/), [Sendgrid](https://sendgrid.com) or [Mailgun](https://www.mailgun.com/))

## Instructions

1. Clone this repository to a project directory
1. Copy `.env` to `.env.local` and update the relevant credentials for the database, SMTP server and connected APIs
1. Run `composer install` to install PHP resources
1. Run `npm install` to install Javascript resources
1. Run `npm run-scipt build` to build WebPack assets (use `npm run-script watch` to monitor for changes)
1. Run `bin/console doctrine:database:create` to create database (if necessary)
1. Run `bin/console doctrine:migrations:migrate` to install database schema
1. Run `bin/console app:install` to create default member statuses
1. Run `bin/console app:user:add <email> --roles=ROLE_ADMIN` to create your first user
1. Run `symfony server:start` to launch the web server
1. Visit `http://localhost:8000` and use your credentials to log in