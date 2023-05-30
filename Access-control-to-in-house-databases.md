To create accounts users have two options
1. Using single sign-on which is available in release version 2.0.0.
2. Using form based registration.

## Setting up single sign-on

### Prerequisites
To Enable SSO for onsite users, site admin must first register an application with a preferred OpenID Connect  identity provider, and obtain these open id access credentials: Client id, Client secret, Authority and CallbackPath. The following sub-sections provide guidelines on how to register an application with major identity providers such as Microsoft - Azure Active Directory (AAD), Google and LDAP providers such as Windows server Active Directory. 

**To use OpenID Connect (SSO), SSL must be enabled please see information here for how to set that up.**

### Azure Active Directory (AAD)

Sign in to the [Azure portal](https://portal.azure.com/).

If you have access to multiple tenants, use the Directories + subscriptions filter  in the top menu to switch to the tenant in which you want to register the application.

Search for and select Azure Active Directory.

Under Manage, select App registrations > New registration.

Enter a Name for your application, for example CCDC-WebCSD. Users of your app might see this name, and you can change it later.

Add the URL  https://{webcsd-url}/signin-oidc in Redirect URI as a single page application (SPA).  Copy /signin-oidc  to be used as the CallbackPath in section 3 (Enabling SSO).

Select Register.

Under Manage, select Authentication

In the implicit grant and hybrid flows section, select ID tokens, and then select save.

Under Manager, select Certificates & Secrets

Select +New client secret, enter a description, select secret expiry date and select Add to generate a client secret. Copy the generate Client secret value

On the Overview page, copy the client id and tenant id.

**Replace <tenant id> in this endpoint https://login.microsoftonline.com/<tenant id>/v2.0  to form the  Authority credential.**

### LDAP
Instructions for setting up LDAP for user access control in On-Site WebCSD can be requested through support@ccdc.cam.ac.uk

### Google

Sign in as a [Google developer](http://console.developers.google.com/).

From the Credentials  tab, select Create Project, provide a project name (could be name of your organization), select a parent organization, and click Create.

Select Configure Consent Screen to configure the OAuth consent screen with information about the application to be registered.

On the OAuth Consent Screen, select the Internal  user type and click  Create.

Complete the customization options as desired and select Back to Dashboard on the summary page.

Return to the Credentials tab and select  +Create Credentials. Choose OAuth client ID.

Select Web Application for the Application Type.

Enter WebCSD  as the client name and select Create.

Copy the generated Credentials and/or download the generated JSON file which includes all the necessary credentials.

**Use https://accounts.google.com/ as the Authority and /signin-google as CallbackPath**

## Using single sign-on in On-Site WebCSD

## Form based registration