### Prerequisites
* Install SmartDocumentor. Get [latest stable version here](http://products.devscope.net/Releases/SmartDocumentor/Publish/SmartDocumentor-3.3.164.0.exe) and see [section 3 - installation](https://github.com/DevScope/ocr-smartdocumentor/wiki/checklist) if you need help. 
* Contact us to the DevScope Support Team at support@devscope.net and let us know you are interested in using product, we will provide you with a license and plafond as well as access to our API.

### Activate your license and plafond
If you already have you license and plafond and you haven't activate them, please check the [section 3.2 Server Installation](https://github.com/DevScope/ocr-smartdocumentor/wiki/Server-Installation/_edit#activate-smartdocumentor-license) to proceed.

### Prepare the project

Clone the repository
```
git clone https://github.com/DevScope/ocr-smartdocumentor.git
```
Open the cloned repository and check the files under **Demo**.

> Libs - SmartDocumentor's dependencies are provided and updated in this folder.

> SDConfig - Workspace configuration. Take a look on our [section 2.1 - Client Configuration](https://github.com/DevScope/ocr-smartdocumentor/wiki/client-configuration).

> SmartDocumentor.GenericPlugin.Demo - Plugin solution. To better customize SmartDocumentor take a look on our [section 2.5 - Plugins](https://github.com/DevScope/ocr-smartdocumentor/wiki/plugins).

This demo includes two workspaces, one with field capture, accessing our API, and other with template matching.
The goal is to make a simple configuration so that you can start adapting SmartDocumentor to your solution now.

### Create local database
SmartDocumentor manages tasks using a simple SQL database. This database must be accessible to the user under which SmartDocumentor is running.
For this demo we'll create a local database with the name **SmartDocumentorDemo**.

![localdatabase.png](https://raw.githubusercontent.com/DevScope/ocr-smartdocumentor/master/docs/media/localdatabase.png "Local Database")

### Create storage shared folder
Local storage must be accessible to the user under which SmartDocumentor is running.
For this demo we'll create a folder named **GenericPluginDemo ** and share to everyone.

![sharedfolder.png](https://raw.githubusercontent.com/DevScope/ocr-smartdocumentor/master/docs/media/sharedfolder.png "Shared Folder")

### Edit/Check Storage Configuration
Here you configure the access to the database and local storage. See details under [section 2.1.2 - Storage Configuration](https://github.com/DevScope/ocr-smartdocumentor/wiki/storage-configuration)
This file is already configured to run with the GenericPluginDemo database and shared folder. 

```
<?xml version="1.0"?>
<Storage xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <StorageList>
    <StorageItem ID="DemoInvoice Docs" ConnectionString="Provider=sdfilesystem;Path=\\Localhost\GenericPluginDemo\DemoInvoice\SDDocs\Faturas;CredentialsMode=None;AuthProtocol=NTLM" />
    <StorageItem ID="DemoInvoice Tasks" ConnectionString="Provider=sdsql;CredentialsMode=None;AuthProtocol=NTLM;sql_data source=.;sql_initial catalog=SmartDocumentorDemo;sql_integrated security=True;sql_provider=System.Data.SqlClient" />
    <StorageItem ID="DemoInvoice Settings" ConnectionString="Provider=sdsql;CredentialsMode=None;AuthProtocol=NTLM;sql_data source=.;sql_initial catalog=SmartDocumentorDemo;sql_integrated security=True;sql_provider=System.Data.SqlClient" />

    <StorageItem ID="DemoTemplate Docs" ConnectionString="Provider=sdfilesystem;Path=\\Localhost\GenericPluginDemo\DemoInvoice\SDDocs\Templates;CredentialsMode=None;AuthProtocol=NTLM" />
    <StorageItem ID="DemoTemplate Tasks" ConnectionString="Provider=sdsql;CredentialsMode=None;AuthProtocol=NTLM;sql_data source=.;sql_initial catalog=SmartDocumentorDemo;sql_integrated security=True;sql_provider=System.Data.SqlClient" />
    <StorageItem ID="DemoTemplate Settings" ConnectionString="Provider=sdsql;CredentialsMode=None;AuthProtocol=NTLM;sql_data source=.;sql_initial catalog=SmartDocumentorDemo;sql_integrated security=True;sql_provider=System.Data.SqlClient" />
  </StorageList>
</Storage>
```

### Configure access to SmartDocumentor API

Our team will provide you with access to our API so you can benefit of automatic field extraction (such as vendor vat, dates, total net, tax value and more).

Edit the file workspace.config.xml under Devscope_DemoInvoice and search for the IDs **WebApiUrl**, **WebApiKey** and  **WebApiSecret** you will find two matches for each, here you have to fill with the values that you got from our team.

### Build the project and start developing  

The project is configured to build to the SmartDocumentor folder, please rectify the path if needed.

![buildsolution.png](https://raw.githubusercontent.com/DevScope/ocr-smartdocumentor/master/docs/media/buildsolution.png "Build Solution")

Take a good look to our [Technical Documentation](https://github.com/DevScope/ocr-smartdocumentor/wiki).
You can give us feedback and send us your questions to: support@devscope.net. 

We'll be updating the documentation and always updating with new features.






