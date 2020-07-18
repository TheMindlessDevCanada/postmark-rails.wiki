# How to Configure Devise to use Postmark Templates (API)
[TheMindlessDevCanada](https://github.com/TheMindlessDevCanada) July 17th, 2020
***
The first thing you need to do is create a custom mailer in `app/mailers` in this example it is `user_mailer.rb`
If you are reading this wiki page, I am assuming you both have a postmark account if not grab one here [Postmark Registration Page](https://account.postmarkapp.com/sign_up) And have a template and layout selected.

One **important** item to remember is to make sure you **assign an alias to your template** (image below)
[Template Alias Location](https://i.ibb.co/df49YCg/Screen-Shot-2020-07-17-at-8-43-45-PM.png)

The items within `self.template_model` are 100% customizable and are shown in your layout / template editors as so: `{{product_name}}` ect...

```
class UserMailer < Devise::Mailer
  include PostmarkRails::TemplatedMailerMixin

  helper :application
  include Rails.application.routes.url_helpers
  include Devise::Controllers::UrlHelpers

  default from: 'from_you@something.com'
  default reply_to: 'support@hammer-lane-industries.com' # Optional 

  def confirmation_instructions(record, token, opts={})
    @admin = record
    @token = token
    # this will pass the data via the postmark-api to your template / layout these fields are 100% customizable and can be cahnged in your template / layout
    self.template_model = { product_name: 'your product',
                            username: @user.username,
                            email: @user.email,
                            confirmation_url: user_confirmation_url(@resource, confirmation_token: @token, subdomain: 'add subdomain here if needed'),
                            login_url: login_root_url(subdomain: 'add subdomain here if needed'),
                            trial_length: '14-days',
                            sender_name: 'What ever you want',
                            action_url: user_confirmation_url(@resource, confirmation_token: @token, subdomain: 'add subdomain here if needed'),
                            parent_company_name: 'Your company name',
                            company_address: 'Your address'}
    mail to: @admin.email, postmark_template_alias: 'devise_user_confirmation'
  end
end
```

Rinse and repeat with unlocks and password mailers, all you will need to know is the urls that you'll be sending the tokens to.

### To finish it all off:

You will need to add a small block to your devise resource model, in this wiki I've used user.rb

```
class User < ApplicationRecord
  devise :database_authenticatable, :confirmable,
         :recoverable, :rememberable, :validatable,
         :timeoutable, :trackable

  def devise_mailer
    UserMailer # Must match your mailer class
  end
end
```

Once this is done, restart your rails server, and give it a go! 

I hope this helps you with hooking Postmark Templates (API) into [Devise gem](https://github.com/heartcombo/devise)