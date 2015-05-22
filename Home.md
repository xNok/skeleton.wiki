Welcome to the skeleton wiki!

## Installation

1. télécharger le projet et le placer au même niveau que votre dossier css
2. mettre a jour le vendor

  `composer install`

3. installer bootstrap-sass

  `gem install bootstrap-sass`

***

Il peut y avoir des erreurs classique avec ruby
> ERROR:  Could not find a valid gem 'bootstrap-sass' (>= 0), here is why:
Unable to download data from https://rubygems.org/ - SSL_connect returned=1 errno=0 state=SSLv3 read server certificate B: certificate verify failed (https://api.rubygems.org/latest_specs.4.8.gz)

Il faut forcer la commande `gem install bootstrap-sass --source=http://rubygems.org`

> ERROR:  While executing gem ... (Encoding::UndefinedConversionError)
    U+2019 to CP850 in conversion from UTF-16LE to UTF-8 to CP850

Il faut changer le mode d'encodage `chcp 1252`
***

4. lancer sass.bat