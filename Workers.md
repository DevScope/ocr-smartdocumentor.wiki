### SmartDocumentor

SmartDocumentor implements workers to read, process and review
documents. It is possible to adjust settings of the pre-built plugins or
create new plugins to interact differently with SmartDocumentor.

#### Folder Monitor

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
1.  1.	protected override void InitializeWorkerMain()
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