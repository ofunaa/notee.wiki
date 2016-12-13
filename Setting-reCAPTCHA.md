## Setting Recaptcha

### 1: Access this site

https://www.google.com/recaptcha/intro/index.html

### 2: Regist your site

https://www.google.com/recaptcha/admin#list

### 3: Get SiteKey and SecretKey

![recaptcha](https://github.com/funaota/public_images/blob/master/notee/recaptcha.png)

### 4: Set SiteKey and SecretKey in notee.rb

edit in config/initializers/notee.rb

```rb
require 'notee'

# Recommendation using .env

Notee.configure do |config|

  ....

  # recaptcha
  config.recaptcha_key = "YOUR SITE KEY"
  config.recaptcha_secret_key = "YOUR SECRET KEY"
  
  ....
  
end

```