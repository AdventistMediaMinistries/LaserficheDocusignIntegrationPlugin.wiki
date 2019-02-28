There are a few key items that need to be given additional attention to maintain system security. These are:

* Permissions on the documents directory (where the signed PDFs are temporarily stored)
* The use of SSL for all webservice links
* Proper installation and configuration of SSL for the Wordpress server itself
* Management of signed PDF files

Ideally the **documents** directory, would be configured as a write-only directory from Wordpress' perspective. Meaning that the webserver process can only drop files, but not list or read them. Wordpress attempts to set correct permissions on plugin installation, but this should be independantly verified external to the installation process. Also, making **documents** owned by a process other than the webserver's (root?) is a good idea and will improve security. The following two commands accomplish this and set permissions so the webserver can only write files, not read or change them (assumes linux and apache running as apache):

    chown root:apache ./documents
    chmod 330 ./documents
    
A valid SSL certificate should be installed on the webserver. It goes without saying that all URLs should be https://, and the webserver should be configured to redirect regular http:// (port 80) traffic to https:/ (port 443).

Proper management of Signed pdf files is vital. DocuSign automatically pushes the signed PDF files to this server via the Webhook URL configured under Settings. Assuming the URL supplied to Docusign uses SSL, this is secure enough, however, once called the finished PDF will be present on the filesystem unencrypted. Because the documents directory resides under the webroot, the only thing preventing public access are the webserver's rules for that folder, and any filesystem permissions that may also be configured. It is imperative that these be set up properly and tested.

Furthermore, it is best practice to delete any PDF files once they have been retrieved. A cron job could be configured for example to move files from the documents directory to a suitable folder in the home directory of a user specifically created to receive them. If this user is not an admin, and the cron job is run as the root user and suitable permissions/ownership is set on the files during the transfer, this can be quite secure. Lastly, provision should be made for any PDFs containing sensitive information to be deleted outright after aging suitably. Don't just leave them around indefinitely. Another cron job could be used to do this.