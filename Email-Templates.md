## E-Mail Templates

Wave allows you to customize the E-Mails it sends using [MJML](https://mjml.io/) files.

If the E-Mail Newsletter Feature is enabled, Wave will populated the Configuration Directory with all the E-Mail templates it uses, 
otherwise it will create them as needed. You may also create them yourself. There are two types of Templates related to E-Mail sending:
full email templates and partials templates. 

### Template files

All templates in Configuration will look as follows:

- templates
  - email
    - default.mjml
    - newsletter.mjml
    - welcome.mjml
  - partials
    - email-article.html
    - email-author.html
    - email-plain-footer.html

Files in the email folder all full templates for mails and will be used for the various functions wave performs. Welcome and Newsletter
are only used when you have enabled the [E-Mail Newsletter](Email%20Newsletter) Feature. The Welcome template is used when a user 
successfully signed up to your newsletter, the newsletter template is used whenever a new article gets distributed. 

The Default template is used for everything else, that includes email confirmation (on signup or when you change your account email), password 
resets, notifications on article status, etc. 