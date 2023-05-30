# Overview

To create accounts users have two options
1. Using single sign-on which is available in release version 2.0.0.
2. Using form based registration.

**Administrators can do a bulk user creation or update.**

The first user to register will be set as the admin, there is no limit on the number of admin accounts.

The admin accounts will have access to the user admin section in the account dropdown in the top right of On-Site WebCSD.

From the user admin sections, you can manage users, roles and view the databases in On-Site WebCSD.

Below are instructions for setting up single sign-on using various providers, how to use single sign-on in On-Site WebCSD and how to create and link accounts using single sign-on.

# Bulk user management **(Admin)**

1. Navigate to the User Admin section. 

![image](https://github.com/ccdc-opensource/on-site-webcsd/assets/84066349/72a00d59-c7cb-441b-8a92-5276922ec16e)

2. Select Bulk Change Users.

![image](https://github.com/ccdc-opensource/on-site-webcsd/assets/84066349/37f394c0-d7f3-4507-900b-eb88217c5be8)

3. Download and populate the Template File or Create a CSV file with user data in the same format.
 
![image](https://github.com/ccdc-opensource/on-site-webcsd/assets/84066349/054fe7bc-5ac1-424e-bef1-b8f7bbfb09bb)

4. Select Select Bulk Change CSV File  to upload the populated CSV file and hit the Upload Bulk Change CSV File button to upload and validate the provided user details.

5. Validation results would be displayed. If any errors are found, you’ll be alerted to make the necessary corrections and re-upload the file.

File with failed validation

![image](https://github.com/ccdc-opensource/on-site-webcsd/assets/84066349/3115cfaa-8383-41d3-ad98-dfe0f8eaf343)

File with successful validation

![image](https://github.com/ccdc-opensource/on-site-webcsd/assets/84066349/0659a03e-02cf-4d9f-8fb7-db5b45a0a77a)

6. After carefully reviewing the user data, click Submit User Changes to finalize the bulk registration/change process.

7. Download the generated report by clicking on the  Export User List to Excel button. This contains the initial passwords for the created accounts.

## FAQ

1. What fields are required on the CSV template file
- Only the Email address is required and Roles are required.

2. What happens when a user already exists?
- The User’s role(s) would be updated

![image](https://github.com/ccdc-opensource/on-site-webcsd/assets/84066349/ba65d8ff-6d1f-4c75-9abd-3e4e2b24e707)

3. I forgot to download the final report containing the user passwords, what do I do?
- Admin would have to reset/change each user's password manually.

4.  Can I update existing users' roles in bulk as well? 
-  Yes, populate the CSV file with the users Email address and their respective updated Roles, upload and the system will automatically update their roles.

 

# Setting up single sign-on **(Admin)**

## Prerequisites
To Enable SSO for onsite users, site admin must first register an application with a preferred OpenID Connect  identity provider, and obtain these open id access credentials: Client id, Client secret, Authority and CallbackPath. The following sub-sections provide guidelines on how to register an application with major identity providers such as Microsoft - Azure Active Directory (AAD), Google and LDAP providers such as Windows server Active Directory. 

**To use OpenID Connect (SSO), SSL must be enabled please see information here for how to set that up.**

## Azure Active Directory (AAD)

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

## LDAP
Instructions for setting up LDAP for user access control in On-Site WebCSD can be requested through support@ccdc.cam.ac.uk

## Google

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

## Enabling single sign-on in On-Site WebCSD

Before proceeding with this section, you must have obtained the required credentials: Authority, ClientId, ClientSecret and CallbackPath.

Update the  environment  section of the docker-compose.enable-sso.yml  file with the credentials.

services:
  webcsd:
    environment:      
      - LoginPageSetup__EnableSSO=true
      - LoginPageSetup__EnableFormBasedLogin=true
      
      - ThirdPartyCredentials__Authority=<Authority>
      - ThirdPartyCredentials__ClientId=<Client Id>
      - ThirdPartyCredentials__ClientSecret=<Client Secret>
      - ThirdPartyCredentials__CallbackPath=<CallbackPath>
      - ThirdPartyCredentials__DisplayName=<Name of SSO provider. Eg. Microsoft>

**Note:  Admin can disable local authentication and require users to strictly sign in with only SSO by setting the LoginPageSetup__EnableFormBasedLogin variable to false**

  2. Finally, include the  docker-compose.enable-sso.yml in the start-up command
  docker-compose -f docker-compose.yml -f docker-compose.enable-sso.yml up -d

***

# Using single sign-on in On-Site WebCSD **(All users)**

## For Existing Users

Users who already have a local account would need to first link their local account to their third party account (Microsoft, Google, etc.) in their profile before using the sign-in button on the login page. This is necessary to avoid changes in user roles and permissions or loss of user’s data. 

First, sign in with your local account.

Navigate to the Profile page

Select External Logins

Select the configured SSO provider (Microsoft, Google, etc.) to link your local account. You’ll be redirected to the provider’s page for sign in and authorisation.

If login succeeds, you’ll be redirected back to the application and be notified that the accounts have been linked successfully.

![image](https://github.com/ccdc-opensource/on-site-webcsd/assets/84066349/cc829f73-03cc-49f8-83bb-fe7030018540)

**Info: This process is only required on first login with SSO. Subsequent logins can be done straight away from the login page by clicking on the Continue with <SSO Provider>**

## New Users

From the Log in page, click Continue with <SSO Provider>  You’ll be redirected to the SSO provider to sign in (if  you’re not already signed in).

On successful authentication, WebCSD will initiate an account registration process which will create a local profile on WebCSD and link it with the third party account you just signed into. 

You will be presented with the Register page as shown below.  Enter your email in the space provided if it was not  pre-populated, and click Register.

![image](https://github.com/ccdc-opensource/on-site-webcsd/assets/84066349/266d1a62-ef6f-4b3a-a4fb-639b8400880a)

You can now proceed to login.

## Disabled Local Authentication

Your site admin, based on company policy, may decide to restrict users to sign in to the application using only SSO, and hence can disable the option to sign in locally with a username and password.

# Form based registration

**Administrators can setup user accounts in bulk so that users do not have to do this individually.**

To create accounts, users need to register for an account if an admin has not created it using the bulk creation process.

Users can then log in and access databases based on their roles.