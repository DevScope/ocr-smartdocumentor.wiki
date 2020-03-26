
### Install Setup

The first step is to install SmartDocumentor Setup. Please follow these
steps:

1.  Run the setup "SmartDocumentor-VERSION.exe" as administrator and
    follow the wizard instructions

!["install_setup.png"](https://github.com/DevScope/ocr-smartdocumentor/blob/master/docs/media/install_setup.png "Install Setup")

11. If any of the prerequisites is missing, the setup will detect and
    ask to install them:

-   Microsoft .Net Framework 4.6.1

-   Microsoft Visual C++ 2010

-   Microsoft Visual C++ 2012

-   Microsoft Visual C++ 2013

-   Microsoft Visual C++ 2015

!["install_setup.png"](https://github.com/DevScope/ocr-smartdocumentor/blob/master/docs/media/install_setup2.png "Install Setup")

12. You must select all prerequisites and restart the computer if
    necessary.

!["install_setup.png"](https://github.com/DevScope/ocr-smartdocumentor/blob/master/docs/media/install_setup3.png "Install Setup")

13. Check accept the terms and conditions. Click "Next"

!["install_setup.png"](https://github.com/DevScope/ocr-smartdocumentor/blob/master/docs/media/install_setup4.png "Install Setup")

14. Choose the installation folder and click Next

!["install_setup.png"](https://github.com/DevScope/ocr-smartdocumentor/blob/master/docs/media/install_setup5.png "Install Setup")

15. Choose the log folder and click Next

!["install_setup.png"](https://github.com/DevScope/ocr-smartdocumentor/blob/master/docs/media/install_setup6.png "Install Setup")

16. Select all components

!["install_setup.png"](https://github.com/DevScope/ocr-smartdocumentor/blob/master/docs/media/install_setup7.png "Install Setup")

17. Click Install.

!["install_setup.png"](https://github.com/DevScope/ocr-smartdocumentor/blob/master/docs/media/install_setup8.png "Install Setup")

18. Click Close

!["install_setup.png"](https://github.com/DevScope/ocr-smartdocumentor/blob/master/docs/media/install_setup9.png "Install Setup")

### Change the user running the windows service

If the Local System user has the necessary permissions, this step is not
needed.

1.  Open Windows services.

!["services.png"](https://github.com/DevScope/ocr-smartdocumentor/blob/master/docs/media/services.png "Services")

2.  Search for "SmartDocumentor ProcessStation". Click Properties.

!["task_manager_processstation_properties.png"](https://github.com/DevScope/ocr-smartdocumentor/blob/master/docs/media/task_manager_processstation_properties.png "task_manager_processstation_properties")

3.  Select "This Account", enter the user information and click "Ok".

!["task_manager_processstation_account.png"](https://github.com/DevScope/ocr-smartdocumentor/blob/master/docs/media/task_manager_processstation_account.png "task_manager_processstation_account")

### Copy the customized configuration

Copy all custom files to the installation folder (C:\\Program Files
(x86)\\DevScope\\SmartDocumentor).

### Configure the configuration path 

19. Open "SmartDocumentor ServiceConfig".

> ![](https://github.com/DevScope/ocr-smartdocumentor/blob/master/docs/media/ServiceConfig_sc.png)

20. Go to "Data Source" tab.

21. On the "Data Location" paste the SmartDocumentor configuration path.

> ![](https://github.com/DevScope/ocr-smartdocumentor/blob/master/docs/media/ServiceConfig_data_soutr.png)

22. Click "Ok"

License and Plafond
============
### Extract the HDI to generate the license

This step if not necessary if you have an unlimited license.

1.  Open "SmartDocumentor ServiceConfig"

2.  Go to "License". Copy the HDI value.

> ![](https://github.com/DevScope/ocr-smartdocumentor/blob/master/docs/media/ServiceConfig_license.png)

3.  Send the information to DevScope at support@devscope.net  so they can generate a new license. 

### Activate SmartDocumentor license

1.  Open "SmartDocumentor ServiceConfig"

2. Go to Tab "License" and click License Info

> ![](https://github.com/DevScope/ocr-smartdocumentor/blob/master/docs/media/ServiceConfig_license2.png)

3. Select "Active using License File" and click "browse"

> ![](https://github.com/DevScope/ocr-smartdocumentor/blob/master/docs/media/ServiceConfig_license_activation.png)

4. Select the file and click "Active License"

### Activate SmartDocumentor Plafond

1.  Open "SmartDocumentor ServiceConfig"

2. Go to Tab "License" and click Plafond Info

![](https://github.com/DevScope/ocr-smartdocumentor/blob/master/docs/media/ServiceConfig_plafond.png)

3. Click Browse, select the file and click "Active Plafond"

![](https://github.com/DevScope/ocr-smartdocumentor/blob/master/docs/media/ServiceConfig_license_activation.png)

Alternatively, it's possible to get the plafond without the file.

1.  Open "SmartDocumentor ServiceConfig"

2. Go to Tab "Others" insert the Account Data supplied by our team and
    click Get Plafond

> ![](https://github.com/DevScope/ocr-smartdocumentor/blob/master/docs/media/ServiceConfig_plafond_activate_get.png)

