## Overview
Enabling Shibboleth will require coordination between your site administrators and IT staff. The basic setup involves the installation of a Shibboleth Service Provider (SP), configuration of the application and updates to your organization records to identify their Shibboleth Identity Providers (IdP). 

**Caveat:** DMPTool belongs to the InCommon Federation and its [Research and Scholarship](https://spaces.internet2.edu/display/InCFederation/Research+and+Scholarship+Attribute+Bundle). This affiliation guarantees that we receive the following metadata from participating institutions:
* Shib_Identity_Provider (e.g. urn:mace:incommon:university.edu)
* displayName (e.g. John Doe)
* givenName (e.g. John)
* sn (e.g. Doe)
* eppn (e.g. John.Doe-university.edu@university.edu)
* mail (e.g. john.doe@university.edu)

## How it Works
- A user clicks on the 'Your institution' button on the Sign in menu. They are then presented with a list of the organizations in your `orgs` table. If an org has a Shibboleth entity id defined in the `org_identifiers` table then the user will be sent to that organization's IdP. 
- After the user logs into their IdP they are sent to the `app/controllers/users/omniauth_callbacks_controller.rb`. This code then attempts to lookup the user by the eppn or mail value provided by the IdP. If a match is found the user is logged in automatically. If their account is not found they are brought to a page asking them to confirm the information provided by their IdP, accept the terms and conditions and create a new account.
- If the organization does not have a Shibboleth entity id defined then the user will be presented with a standard email/password login

To setup Shibboleth for your installation:
1. You will first need to ensure that you have a Shibboleth Service Provider (SP) installed on your application server. Installation and configuration of a Shibboleth SP is beyond the scope of this documentation. Please see: (Shibboleth 2 installation guide)[https://wiki.shibboleth.net/confluence/display/SHIB2/Installation] 

2. 