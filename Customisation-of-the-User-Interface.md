This section details a number of customisations you can make to WebCSD. In order to keep these settings from being accidentally over-written, we recommend putting any customisations in a separate docker-compose file, e.g. docker-compose.customisations.yml. This acts as an [override file](https://docs.docker.com/compose/extends/) which you will have to include in the startup command. Alternatively you could add these settings into the aforementioned db-config file to keep all of your configuration in one place.

#### Adding your own company logo

Replace the standard "CCDC On-Site WebCSD" logo at the top right of the page, with your own company logo, by adding the following to the `webcsd` volumes section of your own docker-compose file.

```
- /path/to/logo/<CompanyLogo.png>:/app/wwwroot/images/On-Site-logo.png
```

As there is no height or width specified when displaying this image, please ensure the replacement is of a reasonable size, to integrate with the layout of the page. For example, the CCDC logo, at the top left of the page, is 142 x 50 pixels.

#### Changing the Identifier text

Change the label used for entry identifiers in the search results list, by adding the following settings to the `webcsd` enironment section of your own docker-compose file.

```
- Customisations__Identifier__Full=<Identifier text>
- Customisations__Identifier__Short=<Identifier text short version>
```

#### Changing the non-CSD entry title

Change the text displayed before the identifier in the main title, when viewing a non-CSD entry, by adding the following setting to the `webcsd` environment section of your own docker-compose file.

```
- Customisations__NonCsdEntryTitle=<In-house entry text>
```

#### Customised Header and Information pages

To add custom HTML above the search form on the home page, create a file containing a HTML snippet and add the following setting to the `webcsd` volumes section of your own docker-compose file.

```
- /path/to/<Custom_Header.html>:/app/wwwroot/static/HomeHeader.html
```

Clicking on `About This Service` in the footer or accessing `/access-structures-information` brings up the information page. To add custom HTML for this page, create a file containing a HTML snippet and add the following setting to the `webcsd` volumes section of your own docker-compose file.

```
- /path/to/<Custom_Information.html>:/app/wwwroot/static/Information.html
```

**PLEASE NOTE:** The content of these pages is rendered by the site as is, without encoding or validation. Any embedded scripts in HomeHeader.html or Information.html will run. It is the site administrator's responsibility to ensure that these pages are properly secured.