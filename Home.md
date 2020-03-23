![smartdocumentor.png](https://raw.githubusercontent.com/DevScope/ocr-smartdocumentor/master/docs/media/smartdocumentor.png "SmartDocumentor")

# SmartDocumentor Technical Documentation

* [1. Introduction ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/Introduction)

* [1.1 Overview ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/overview)

* [1.1.1 Scanning - Scan Station ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/scanning---scan-station)

* [1.1.2 Processing - Process Station ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/processing---process-station)

* [1.1.3 Review - Review Station ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/review---review-station)

* [1.1.4 Templates - Template Editor ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/templates---template-editor)

* [1.1.5 Management - Management Station
* ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/management---management-station)

* [1.1.6 SmartDocumentor's Assumptions ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/smartdocumentors-assumptions)

* [1.1.7 Workflow ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/workflow)

* [1.2 Extensibility and future versions
* ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/extensibility-and-future-versions)

* [2. Customize SmartDocumentor ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/customize-smartdocumentor)

* [2.1 Client Configuration ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/client-configuration)

* [2.1.1 Service Configuration ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/service-configuration)

* [2.1.2 Storage Configuration ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/storage-configuration)

* [2.1.3 Plafond ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/plafond)

* [2.2 Workflow ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/workflow-1)

* [2.2.1 Workspace.config.xml ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/workspace.config.xml)

* [2.2.2 Local Vs Global ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/local-vs-global)

* [2.2.3 Scan Station ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/scan-station)

* [2.2.4 Review Station ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/review-station)

* [2.2.5 Process Station ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/process-station)

* [2.3 Project Structure ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/project-structure)

* [2.4 Workers ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/workers)

* [2.4.1 SmartDocumentor ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/smartdocumentor)

* [2.4.2 Custom Worker ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/custom-worker)

* [2.5 Plugins ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/plugins)

* [2.5.1 Scan Plugin ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/scan-plugin)

* [2.5.2 Review Plugin ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/review-plugin)

* [2.6 Debug ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/debug)

* [3. Installation ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/installation)

* [3.1 Checklist ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/checklist)

* [3.1.1 Requirements ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/requirements)

* [3.1.2 Firewall and Antivirus Exclusions (Servers & Clients)
* ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/firewall-and-antivirus-exclusions-servers-clients)

* [3.2 Server Installation ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/server-installation)

* [3.2.1 Install Setup ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/install-setup)

* [3.2.2 Change the user running the windows service
* ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/change-the-user-running-the-windows-service)

* [3.2.3 Copy the customized configuration
* ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/copy-the-customized-configuration)

* [3.2.4 Configure the configuration path
* ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/configure-the-configuration-path)

* [3.2.5 Extract the HDI to generate the license
* ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/extract-the-hdi-to-generate-the-license)

* [3.2.6 Activate SmartDocumentor license
* ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/activate-smartdocumentor-license)

* [3.2.7 Activate SmartDocumentor Plafond
* ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/activate-smartdocumentor-plafond)

* [3.3 Review and Scan Station Installation
* ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/review-and-scan-station-installation)

* [3.3.1 Install Setup ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/install-setup-1)

* [3.3.2 Copy the customized configuration
* ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/copy-the-customized-configuration-1)

* [3.3.3 Configure the configuration path
* ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/configure-the-configuration-path-1)

* [3.3.4 Extract the HDI to generate the license
* ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/extract-the-hdi-to-generate-the-license-1)

* [3.3.5 Activate SmartDocumentor license
* ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/activate-smartdocumentor-license-1)

* [3.4 Update SmartDocumentor ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/update-smartdocumentor)

* [3.5 Update SmartDocumentor Plugin ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/update-smartdocumentor-plugin)

* [4. Troubleshooting Overview ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/troubleshooting-overview)

* [4.1 Introduction ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/introduction-1)

* [4.2 Log folder ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/log-folder)

* [4.3 Database ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/database)

* [4.3.1 Tables ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/tables)

* [4.3.2 Queue States ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/queue-states)

* [4.3.3 SmartDocumentor Task XML ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/smartdocumentor-task-xml)

* [4.3.4 Documents in Tasks ](#https://github.com/DevScope/ocr-smartdocumentor/wiki/documents-in-tasks)