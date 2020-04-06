### SmartDocumentor

SmartDocumentor implements workers to read, process and review
documents. It is possible to adjust settings of the pre-built plugins or
create new plugins to interact differently with SmartDocumentor.
Here we show how to configure:
1. [Custom Worker](https://github.com/DevScope/ocr-smartdocumentor/wiki/Workers#custom-worker)
1. [Process Invoice](https://github.com/DevScope/ocr-smartdocumentor/wiki/Workers#process-invoice)
1. [Folder Monitor](https://github.com/DevScope/ocr-smartdocumentor/wiki/Workers#folder-monitor)
1. [Pop3 Monitor](https://github.com/DevScope/ocr-smartdocumentor/wiki/Workers#pop3-monitor)

### Custom Worker

When creating a plugin, it is possible to implement custom workers. In
order to initiate a new worker first the class must inherit from
**BaseWorker**:
````
17.	public class GenericOutputWorker : BaseWorker
18.	    {}

````

In addition, there are two methods that must be overwritten, first is
**InitializeWorkerMain** and second **ProcessItem**.

The example that follows, shows how a simple is using **GenericPlugin**
to read fields from a source and them process and write them into the
task.
````
1.  protected override void InitializeWorkerMain()
2.	{
3.	    if (WorkerSettings.TryGetValue("ForceExtractedFieldList", out string forceExtractedFieldListSetting))
4.	    {
5.	        if (!bool.TryParse(forceExtractedFieldListSetting, out forceExtractedFieldList))
6.	        {
7.	            throw new ArgumentException($"Invalid argument 'ForceExtractedFieldList'. Value: '{forceExtractedFieldListSetting}'.");
8.	        }
9.	    }
10.	}
11.	 
12.	public override void ProcessItem(SDTask task)
13.	{
14.	    this.ExtractedFieldList = new List<ExtractedField>();
15.	    this.OcrJobResultList = task.GetOrc();
16.	    this.OcrJobResultByPageNumber = task.GetOrcByPageNumber();
17.	    this.InvoiceData = task.GetInvoiceData();
18.	    if (this.InvoiceData != null)
19.	    {
20.	        foreach (ExtractedField item in this.InvoiceData.Fields)
21.	        {
22.	            if ((string.IsNullOrEmpty(task.GetPropertyValue(item.FieldName)) || forceExtractedFieldList) &&
23.	                    !string.IsNullOrEmpty(item.Entity?.Text))
24.	            {
25.	                this.AddOrReplaceExtractedField(item);
26.	                task.SetPropertyValue(item.FieldName, item.Entity.GetEntityTextValue(item.FieldName, Editors.CaptureFieldDataType.String));
27.	            }
28.	        }
29.	    }
30.	    this.SetTaskData(task);
31.	} 
````


### Process Invoice

Setting if the document is to send to field extraction is simplified with this worker. It was developed under Generic Plugin Workers and is to be included inside the process station workflow. It includes common configurations that may be considered before sending the document to the API. Also allows the client to have its own keys and settings to the API.

##### Parameters

* **WebApiUrl** -- SmartDocumentor's API URL;
* **WebApiKey** -- SmartDocumentor's Key;
* **WebApiSecret** -- SmartDocumentor's Secret; 
* **RemoveVendorVATMetadataField** -- Removes the VendorVAT field if this field on only on the template metadata. When this field in only on the template metadata, it will have no bounds.
* **RemoveCalculatedFields** -- Removes all fields that were automatically calculated by SmartDocumentor API;
* **UseTaskOCR** -- If \"false\" SmartDocumentor runs the OCR before sending to the API, this will not attach the OCR to the task;
* **UseOnlyFirstPage** -- If \"false\" and document has more than one page SmartDocumentor will use both fisrt and last page to detect entities.

Setting Process Invoice in the _workspace.config.xml_ should be similar to this: 

````
<Step From="OCRCompleted" Using="ProcessInvoiceWorker" To="DocumentRecognized" Assembly="SmartDocumentor.GenericPlugin" Namespace="SmartDocumentor.GenericPlugin.Workers">
  <SettingList>
    <Setting Name="WebApiUrl" Value="" />
    <Setting Name="WebApiKey" Value="" />
    <Setting Name="WebApiSecret" Value="" />
    <Setting Name="RemoveCalculatedFields" Value="False" />
    <Setting Name="CustomerFiscalNumber" Value="" />
    <Setting Name="UseTaskOCR" Value="False" />
    <Setting Name="UseOnlyFirstPage" Value="false" />
  </SettingList>
</Step>
````


### Folder Monitor

One of the common documents input it\'s by folder, for that
SmartDocumentor contains a folder monitor worker that will allow process
files with different parameters.

Folder monitor is one of the core components of SmartDocumentor**.** It
is possible to set a post processing action and if needed, to separate
the document in multiples ones or even just to remove white pages.

Currently, folder monitor allows separation by white pages, any n-pages
or barcodes. Is also possible to set the destiny of the input file to be
deleted, moved to the storage folder or uploaded to any other storage.

##### Parameters

-   **Folders** -- the folders to monitor.
-   **FilePatterns** -- by default is used the following pattern
    \"\*.tif\|\*.tiff\|\*.pdf\|\*.jpg\|\*.png\".
-   **SubFoldersLevel** -- How many sub-folders levels to monitor, root
    is 0.
-   **TaskProperties** -- Allows to set pair of key and values in the
    task. Example: \"\_BatchName=User1;
    \_DocumentPreProccessedStatus=True\"
-   **SearchTimerInterval** -- default 10000(in milliseconds),
    corresponds in 10 seconds.
-   **InputFileDestination** -- as previously mentioned, where to move
    the read file. Delete, MoveToStorageID or MoveToConnectionString.
-   **MoveDocStorageConnectionString** -- if MoveToConnectionString is
    selected it is needed a connection string.
-   **DocSeparationEnabled** - \"true\" - Whether "True" or "False" if
    enabled.
-   **DocSeparationMethod** - previously mentioned. Default is None but
    is accepted the values BlankPage, EveryNPages or Barcodes.
-   **DocSeparationBarcodeType** -- Type or barcode, if enabled. Example
    Code128.
-   **DocSeparationBarcodeValueIsRegExpression** - - \"true\" - Whether
    "True" or "False" if DocSeparationBarcodeValue is a regex.
-   **DocSeparationBarcodeValue** -- The value of the barcode to detect.
    It can be regex.
-   DocSeparationBarcodeMinConfidence -- 0 to 100.
-   DocSeparationBarcodeTaskProperty -- name of the property.
-   **BarcodeExcludePageWithBarcode** - \"true\" - Whether "True" or
    "False" if to remove the barcode page.
-   **IgnoreBlankPagesEnabled** - \"true\" - Whether "True" or "False"
    if enabled.
-   IgnoreBlankPagesThreshold - 0 to 8

Setting Folder Monitor in the _workspace.config.xml_ should be similar to this: 
```
69.    <Pipeline Target="ProcessStation" RunAt="Service">
70.      <StepList>
71.        <Step Using="FolderMonitorWorker" To="FileImportedFromFolder">
72.          <SettingList>
73.            <Setting Name="Folders" Value="\\localhost\GenericPluginDemo\DemoInvoice\Input" />
74.            <Setting Name="FilePatterns" Value="*.pdf|*.tif*" />
75.            <Setting Name="TaskProperties" Value="_BatchName=PastaInput" />
76.            <Setting Name="SearchTimerInterval" Value="30000" />
76.            <Setting Name="InputFileDestination" Value="MoveToConnectionString" />
77.            <Setting Name="MoveDocStorageConnectionString" Value="Provider=SDFilesystem;Path=\\localhost\GenericPluginDemo\DemoInvoice\Input_ARCHIVE;CredentialsMode=None;AuthProtocol=NTLM;IsPasswordSecure=True" />
78.          </SettingList>
79.        </Step>
80.        <Step From="FileImportedFromFolder" Using="DocUploadWorker" To="DocFromFolderUploaded">
81.          <RetryPolicyConfig Type="RetryN" NumberOfRetries="5" IntervalBetweenRetries="5" />
82.          <SettingList />
83.        </Step>
84.        <Step From="DocFromFolderUploaded" Using="TaskUploadWorker" To="Workspace:ToProcess">
85.          <RetryPolicyConfig Type="RetryN" NumberOfRetries="5" IntervalBetweenRetries="5" />
86.          <SettingList />
87.        </Step>

```

### Pop3 Monitor

In alternative to other input origins it is possible to configure an email as source for the documents. The configuration is facilitated by this worker, in which it is only needed to configure the host information as well as the account user and password. What the worker will do is try to get valid attachments from emails and create a new task from the resulting file. 

##### Parameters

* **Hostname** -- Connection hostname;
* **Port** -- Connection port;
* **UseSSL** -- If to use SSL;
* **Username** -- Account username;
* **Password** -- Account password;
* **SearchTimerInterval** -- Get email messages time interval in millisecond;
* **MinimumAttachmentHeight** -- File Minimum Height;
* **MinimumAttachmentWidth** -- File Minimum Width;
* **ValidAttachmentFileExtensions** -- File Valid Extensions.

Setting Pop3 Monitor in the _workspace.config.xml_ should be similar to this: 

````
<Step Using="Pop3MonitorWorker" To="FileImportedFromFolder">
  <SettingList>
    <Setting Name="Hostname" Value="Outlook.office365.com" />
    <Setting Name="Port" Value="995" />
    <Setting Name="UseSSL" Value="True" />
    <Setting Name="Password" Value="Password" />
    <Setting Name="Username" Value="Username" />
    <Setting Name="SearchTimerInterval" Value="90000" />
    <Setting Name="MinimumAttachmentHeight" Value="800" />
    <Setting Name="MinimumAttachmentWidth" Value="500" />
    <Setting Name="ValidAttachmentFileExtensions" Value=".jpg|.jpeg|.bmp|.tif|.tiff|.png|.pdf" />
  </SettingList>
</Step>
````