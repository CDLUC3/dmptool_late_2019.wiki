## Overview

The DMPTool (and DMPRoadmap in general) use the FastGettext gem for managing internationalization. Several of the gems however continue to use the standard Rails I18n system so their specific translations files continue to reside in the `config/locales/` directory.

Notes on creating translations:
* Do not translate any text contained in the `%{}` markup. They act as placeholders for variables defined elsewhere in the system. For example `%{organisation_name}` or `%{username}`

Steps to translate:
1. Fork this repository and create a new branch for your translations (e.g. ja-translations)
2. Run the rake task to ensure that all of the most recent translatable text is identified `bundle exec rake gettext:find`
3. Run the rake task to add your language if it does not already exist in 'config/locale/': `bundle exec rake gettext:add_language[ja]`. (Use the correct ISO-639 language code and include the regional identifier if necessary. For example 'en-US' instead of 'en')
4. Update the .po file for your language (e.g. 'config/locale/ja/app.po')
5. Make copies of the following files in 'config/locales' and update accordingly for your language: 'en_US.yml' (note that you only need to translate the dates/times at the very top of this file), 'devise/devise.en_US.yml', 'bootstrap/en_US.bootstrap.yml', 'contact_us/contact_us.en_US.yml'
6. Add your language identifier to the 'db/seeds.rb' file so that it is available for new installations
7. Run the following rake task to add your language to the database for your own installations: `bundle exec rake gettext:add_language_to_database[code,name,is_default]` where 1 = true for the is_default argument. For example `gettext:add_language_to_database[ja,日本語,0]`
8. Commit your changes and push your branch back up to Github
9. Submit a Pull Request back to this repository to get your translations integrated into the core codebase