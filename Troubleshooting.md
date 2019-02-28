Here are the stages a document goes through from when the webservice is first called, to when the finished signed document is returned to the filesystem:

1. Webservice call.
2. User clicks signature link.
3. DocuSign returns signed document via Webhook.
4. Document is saved to **/documents** folder.
5. Webservice call

When the webservice is POSTed to, the plugin code passes the received parameters directly to Docusign and receives in return an envelope ID. An entry is recorded in the local database, which is displayed as the next entry in the **Documents History** table below. That entry will look like the following:

![image](https://user-images.githubusercontent.com/39636957/53600418-6345e380-3b5e-11e9-93f0-0a2f5ff05e81.png)

Simultaneously with the database entry described, a one-time-use signature link is created and returned to the process that called the webservice. This link is valid for 30 days or until clicked, whichever happens first. If the Date/Time stamp is all 0s as shown in the example above, this is positive indication that the process has only progressed as far as step 1.

### Signature link

When the signature link is clicked, the plugin uses the envelope ID to retrieve an embedded signing ceremony link from DocuSign, and the user's browser is redirected to it immediately. At the same time the Date/Time stamp is updated, and observing that fact in the Document History table is the only management UI indication that step 2 for a particular document is now complete.

![image](https://user-images.githubusercontent.com/39636957/53600464-7b1d6780-3b5e-11e9-8b05-9f1efe9b26a5.png)

### DocuSign returns signed document

Steps 3 and 4 happen simultaneously. Once signing is complete. DocuSign calls the webhook URL configured in the envelope (see Setup Parameters tab below), passing back the finished PDF. This PDF is saved to /documents and the DB entry is updated yet again with the current Date/Time stamp, and the file name of the saved PDF. One can verify this is all complete by observing the changes to the Document History row in question as indicated in this image:

![image](https://user-images.githubusercontent.com/39636957/53600504-94261880-3b5e-11e9-9793-8ff50d161826.png)

The date/time shown at this stage, is the date/time (within a minute or two) of when the document was actually signed. The display of the PDF file name instead of just the envelope ID is confirmation that the signed PDF was received successfully from DocuSign and written to the local filesystem.