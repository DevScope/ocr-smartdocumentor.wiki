As most workers will be called from process station this part of the
settings will be more complex, it's also common to send parameters to
the workers, that can be passed as settings

```{=html}
60.	<Pipeline Target="ProcessStation" RunAt="Service">
61.	  <StepList>
62.	    <Step From="Workspace:ToProcess" Using="PrefetchWorker" To="ToProcess">
63.	      <SettingList>
64.	        <Setting Name="DownloadDoc" Value="True" />
65.	        <Setting Name="bufferSize" Value="5" />
66.	      </SettingList>
67.	    </Step>
68.	    <Step From="ToProcess" Using="ProcessInvoiceWorker" To="DocumentRecognized" Assembly="SmartDocumentor.GenericPlugin" Namespace="SmartDocumentor.GenericPlugin.Workers">
69.	      <SettingList>
70.	        <Setting Name="WebApiUrl" Value="" />
71.	        <Setting Name="WebApiKey" Value="" />
72.	        <Setting Name="WebApiSecret" Value="" />
73.	        <Setting Name="RemoveCalculatedFields" Value="True" />
74.	        <Setting Name="CustomerFiscalNumber" Value="" />
75.	      </SettingList>
76.	    </Step>    
77.	    <Step From="DocumentRecognized" Using="OCRExtractionWorker" To="OCRCompleted">
78.	      <SettingList>
79.	        <Setting Name="OcrSavePageText" Value="False" />
80.	      </SettingList>
81.	    </Step>
82.	    <Step From="OCRCompleted" Using="BaseProcessDocumentWorker" To="DocumentProcessed" Assembly="SmartDocumentor.GenericPlugin" Namespace="SmartDocumentor.GenericPlugin.Workers">
83.	      <SettingList />
84.	    </Step>
85.	    <Step From="DocumentProcessed" Using="TaskUploadWorker" To="Workspace:ToReview">
86.	      <RetryPolicyConfig Type="RetryN" NumberOfRetries="5" IntervalBetweenRetries="5" />
87.	      <SettingList />
88.	    </Step>
89.	    <Step From="Workspace:ToIntegrate" Using="RouterWorker" To="Integrated">
90.	      <SettingList>
91.	        <Setting Name="route:Integrate" Value=""{$ReviewAction}"=="Integrate Document"" />
92.	        <Setting Name="route:Deleted" Value=""{$ReviewAction}"=="Delete Document"" />
93.	      </SettingList>
94.	    </Step>
95.	    <Step From="Deleted" Using="TaskUploadWorker" To="Workspace:Deleted">
96.	      <RetryPolicyConfig Type="RetryN" NumberOfRetries="5" IntervalBetweenRetries="5" />
97.	      <SettingList />
98.	    </Step>
99.	    <Step From="Integrate" Using="GenericOutputWorker" To="Integrated" Assembly="SmartDocumentor.GenericPlugin.Demo" Namespace="SmartDocumentor.GenericPlugin.Demo.Workers">
100.	      <SettingList>
101.	        <Setting Name="OutputFolder" Value="C:\devscope\DemoInvoice\Output" />
102.	        <Setting Name="ConfigFileName" Value="SmartDocumentor.GenericPlugin.InvoiceDemo.Fields.xml" />
103.	        <Setting Name="PluginId" Value="Invoice" />
104.	      </SettingList>
105.	    </Step>
106.	    <Step From="Integrated" Using="TaskUploadWorker" To="Workspace:Final">
107.	      <SettingList />
108.	    </Step>
109.	  </StepList>
110.	  <Design>
111.	    <Elements />
112.	  </Design>
113.	</Pipeline>
```