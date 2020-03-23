Storage configuration it's a structural component of SmartDocumentor
workflow. The file must include always the configuration to the folder
were the input documents are stored (**Docs**), as well as the
configurations for the tasks (**Tasks**), most common an SQL database.

Mandatory attributes are:

1.  **ID**: workspace name followed by the tag (Docs, Tasks,
    Docs\_History)

2.  **ConnectionString**: define provider parameters needed as: path,
    credentials mode, authentication protocol. In the case of SQL
    provider also: SQL data source, SQL initial catalog, SQL integrated
    security and SQL provider.

Example of storage.config.xml:
```{=html}
1.	<?xml version="1.0"?>
2.	<Storage xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
3.	  <StorageList>
4.	    <StorageItem ID="DemoInvoice Docs" ConnectionString="Provider=sdfilesystem;Path=C:\devscope\DemoInvoice\SDDocs\Faturas;CredentialsMode=None;AuthProtocol=NTLM" />
5.	    <StorageItem ID="DemoInvoice Tasks" ConnectionString="Provider=sdsql;CredentialsMode=None;AuthProtocol=NTLM;sql_data source=.;sql_initial catalog=SmartDocumentorDemoInvoice;sql_integrated security=True;sql_provider=System.Data.SqlClient" />
6.	  </StorageList>
7.	</Storage>
```