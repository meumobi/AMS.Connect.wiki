# Enabling Heroku to Access Gmail via IMAP

## Enabling the IMAP extension on Heroku
To enable the extension on heroku enviroment, you need to add the 'ext-imap' on your composer.json file. 

Obs: After add this new line, don't forget to run `composer update` to also update the composer.lock file.

```
"require": {
        "php": ">=5.6.4",
        "ext-imap": "*",
        ...
    },
```

Then when you push this updates, the heroku will install and enable the extension on application enviroment.


See other extensions avaiable on: https://devcenter.heroku.com/articles/php-support

## Gmail Settings

### Login to your gmail account, enable imap.

### Enabling Access to Less Secure Apps on Gmail Settings

Go to https://www.google.com/settings/security/lesssecureapps and turn on the access.

### Unlock Access

Go to https://accounts.google.com/b/0/DisplayUnlockCaptcha and click on 'Continue' to enable the access.


