## Overview

The DMPTool (and DMPRoadmap in general) use the FastGettext gem for managing internationalization. Several of the gems however continue to use the standard Rails I18n system so their specific translations files continue to reside in the `config/locales/` directory.

**Notes on creating translations:**
* Do not translate any text contained in the `%{}` markup. They act as placeholders for variables defined elsewhere in the system. For example `You are now a member of %{organization_name} organization` or `%{username} has shared a plan with you.`

**Remove the fuzzy comment:**
* DMPRoadmap also makes use of an online translation tool call Pootle which, when downloaded and merged with the codebase, adds some markup to identify translations that it has made automatically (without user intervention). If a translation is preceded by a `#, fuzzy` comment, then it will not be used by the application. You will need to remove the comment and confirm/fix the automatically generated translation
```yaml
#, fuzzy
msgid " Share note"
msgstr "Partager la note"
```

## Steps to translate:
1. Fork this repository and create a new branch for your translations (e.g. ja-translations)
2. Run the rake task to ensure that all of the most recent translatable text is identified `bundle exec rake gettext:find`
3. Run the rake task to add your language if it does not already exist in 'config/locale/': `bundle exec rake gettext:add_language[ja]`. (Use the correct ISO-639 language code and include the regional identifier if necessary. For example 'en-US' instead of 'en')
4. Update the .po file for your language (e.g. 'config/locale/ja/app.po')
5. Make copies of the following files in 'config/locales' and update accordingly for your language: 'en_US.yml' (note that you only need to translate the dates/times at the very top of this file), 'devise/devise.en_US.yml' (used for sign in, account creation, password resets, etc.), 'bootstrap/en_US.bootstrap.yml', 'contact_us/contact_us.en_US.yml' (used by the Contact page)
6. Add your language identifier to the 'db/seeds.rb' file so that it is available for new installations (optional)
8. Commit your changes and push your branch back up to Github
9. Submit a Pull Request back to this repository to get your translations integrated into the core codebase

## Steps to activate/enable a new translation

If you are running an instance of this codebase you will need to do the following to make a new language available for your users once the work above has been completed:
1. Run the following rake task to add your language to the database for your own installations: `bundle exec rake gettext:add_language_to_database[code,name,is_default]` where 1 = true for the is_default argument. For example `gettext:add_language_to_database[ja,日本語,0]`
2. Restart your server
3. Navigate to your home page and verify that the language appears in the menu next to 'Sign in'. Select the new language and make sure that the translations appear