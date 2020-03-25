Client configuration starts by defining a directory which contains the
workspaces for the full process, from receiving documents to saving or
integrating its output.

The root directory must contain the service configuration and the
storage configuration, this folder has been nominated as SDConfig. This
folder must be always accessible and is a shared folder in the network.

Below we show an example of a SDconfig folder, the structure for each
file will be approached in the following sections.

!["sdconfig_folder.png"](https://github.com/DevScope/ocr-smartdocumentor/blob/master/docs/media/sdconfig_folder.png "SDconfig Folder")

Inside the folder Workspaces it is possible to set one or many
workspaces. Each workspace has a different name and
**workspace.config.xml**, this workflow will be approached in the [2.2 Workflow ](https://github.com/DevScope/ocr-smartdocumentor/wiki/workflow-settings) section.