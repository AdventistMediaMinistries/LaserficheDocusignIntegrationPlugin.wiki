# Introduction

This plugin is meant to complement a DocuSign account with API access. It provides a facilty for obtaining legally binding signatures in the context of a custom website using DocuSign's functionality. PDFs requiring signatures are injected via a web service, and the signed documents are returned to the local filesystem in the "/documents" folder of the webroot directory.

Here's a representative case: /var/www/wordpress/documents/

For security reasons, it is highly recommended that any signed PDFs returned to /documents be removed immediately (see section on Security for a lengthier discussion). A cron job is one way to do that.

Additional documentation is available as follows:
* [Installation](https://github.com/AdventistMediaMinistries/LaserficheDocusignIntegrationPlugin/wiki/Installation)
* Security
* Web Service
* Signed PDFs
* Troubleshooting