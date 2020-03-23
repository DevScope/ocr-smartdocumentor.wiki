### Scan Plugin

The scan plugin allows the creation of custom plugins. The settings and
form adaptations are similar to the Review Plugin that is approached in
the next section 2.5.2 Review Plugin

!["sd_scanstation_plugin.png"](https://github.com/DevScope/ocr-smartdocumentor/blob/master/docs/media/sd_scanstation_plugin.png "Scan Station Plugin.png")

### Review Plugin

The review plugin allows personalize review station to configure
specific fields for each client, the next example contains three combo
box with options from the database, three text fields with results from
the SmartDocumentor API and a grid, where its shown the documents
tabular text by line.

!["sd_reviewstation_plugin.png"](https://github.com/DevScope/ocr-smartdocumentor/blob/master/docs/media/sd_reviewstation_plugin.png "Review Station Plugin")

It is possible to configure the Review Plugin based on the generic
plugin or template. You can set the Review plugin as is shown below.

The example is for a review based on Generic plugin. The Review Plugin
must inherit from **BaseReviewPlugin**, it\'s common afterward to
customize the messages to the users.

Note that the **LearningActive** is set to false on Debug, this will
prevent the application from sending test files to the SmartDocumentor
API.
````
33.	public partial class ReviewPlugin : BaseReviewPlugin
34.	{
35.	   #region Properties
36.	 
37.	   protected override string ConfigFileName {get {return "SmartDocumentor.Client.Fields.xml";}}
38.	   protected override string PluginId {get {return "Invoice";}}
39.	   protected override bool ShowVendorFinder {get{return false;}}
40.	   protected override bool ShowVendorHeader {get{return false;}}
41.	#if DEBUG
42.	   protected override bool LearningActive {get{return false;}}
43.	#else
44.	   protected override bool LearningActive {get{return true;}}
45.	#endif
46.	   protected override bool ShowReviewErrorMessageToUser {get{ return true;}}
47.	   protected override string ReviewErrorMessage {get{return "Valide os campos em erro!";}}
48.	   protected override string MandatoryFieldErrorMessage {get { return "Campo '{0}' é obrigatório";}}
49.	   protected override string PluginLoadErrorMessage {get{ return "Erro no plugin. Por favor contacte o departamento de informática";}}
50.	   protected override bool RunInvoiceValidations {get{return false;}}
51.	   protected override bool ShowDeleteConfirmationMessage {get{ return true;}}
52.	   protected override string DeleteConfirmationMessage {get{return "Tem a certeza que deseja eliminar?";}}
53.	
54.	  #endregion
55.	…

````
The next example shows the reading from settings on the configuration to
the class.

````
1.	public ReviewPlugin(){
2.	}
3.	public override void SetCustomProperties(Dictionary<string, object> customProperties)
4.	{
5.		base.SetCustomProperties(customProperties);
6.	 	if (!customProperties.ContainsKey(Constants.Settings.ConnectionString))
7.		{
8.		throw new ArgumentNullException(Constants.Settings.ConnectionString);
9.		}
10.	 	if (!customProperties.ContainsKey(Constants.Settings.LocationId))
11.		{
12.		throw new ArgumentNullException(Constants.Settings.LocationId);
13.		}
14.	 	var connectingString = customProperties[Constants.Settings.ConnectionString].ToString();
15.		var locationId = customProperties[Constants.Settings.LocationId].ToString();
16.	} 
````
