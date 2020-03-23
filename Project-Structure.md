The Demo project serves as a base for customizing SmartDocumentor to a
specific client, for any generic plugin-based project.

!["demo_example.png"](https://github.com/DevScope/ocr-smartdocumentor/blob/master/docs/media/demo_example.png "Demo Example")

The Demo provides an example of how to configure a Review Plugin, mostly
because this is the most common type of customization that is required.

So, under the **ReviewPlugin** folder, it will the user control form
where it will be configured the actions. This form will not be editable
from the Design but instead, it will be possible to configure the
methods that it is inheriting. This will be approached in section 2.5.2
Review Plugin.

Under **Workers** it set the custom workers, normally these workers do
specific actions for preprocessing the retrieved data from the client
documents and set the integration actions for the output from the client
choice. This Demo contains the **ProcessDocumentWorker** that is always
present. The two other workers are common examples of export the data
and integrate with the client environment.