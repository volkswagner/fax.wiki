The setup involves going to the Telnyx Dashboard and obtaining keys and ids to initiate communication.

## Adding a Fax Sender

The Fax Sender is the main actor in sending faxes. It is also the identifier so it should be tied with a phone number registered in Telnyx.   
**Note**: The Fax Sender doc can only be accessed by the System Manager or the Fax Sender as it deals with crucial information.

1. Create a new Fax Sender doc.  
2. Select the User.  
3. Go to [https://portal.telnyx.com/](https://portal.telnyx.com/) to obtain values for the other fields.  
4. To generate an API key, do the following: (ref: [https://support.telnyx.com/en/articles/4305158-api-keys-and-how-to-use-them](https://support.telnyx.com/en/articles/4305158-api-keys-and-how-to-use-them))  
   1. Click the user icon located at the top-most right of the website.  
   2. Click the ‘API Keys’ drop-down item.  
   3. A table of API Keys will be displayed. If there’s none, make a new one by clicking the ‘Create API Key’ button. Otherwise, select a row and click its pen icon.  
   4. In the pop-up window that appears, add tags if necessary.  
   5. Click the 'Create' button.  
   6. Copy the generated API Key—the alphanumeric text.  
5. Go back to the Fax Sender form and paste the copied text to the ```api_key``` field.  
6. To generate a Connection ID, go back to the Telnyx Portal and do the following:  
   1. Navigate to the sidebar.  
   2. Expand the ‘Realtime Communications’ accordion.  
   3. Click ‘Fax’ and choose ‘Programmable Fax’.  
   4. On the right hand pane, look for and click the ‘Create Fax App’ button.  
   5. Fill out the Fax App form and copy the Application ID—the 19-digit text.  
   6. Save the form.  
7. Go back to the Fax Sender form and paste the copied text to the ```connection_id``` field.  
8. Save the doc.

## Connecting the Webhook Receiver

The webhook receiver communicates with Telnyx to update the Outgoing Fax status.

1. Go to [https://portal.telnyx.com](https://portal.telnyx.com)   
2. Navigate to the sidebar.  
3. Expand the ‘Realtime Communications’ accordion.  
4. Click ‘Fax’ and choose ‘Programmable Fax’.  
5. Edit the Fax App created during Connection ID generation.  
6. Set the Fax Webhook URL field of the app to ```<sitename>/api/method/telnyxWebhook.```  
7. Configure the Webhook Event Subscription section to listen for fax events.

## Sending a Fax

Fax sending is facilitated by the Outgoing Fax doc. Before sending a fax, ensure that the current user has a Fax Sender profile.

1. Create a new Outgoing Fax doc.  
2. Enter the Recipient’s Number.  
3. Attach the document to fax.  
4. Save the doc so the ‘Send Fax’ button appears.  
5. Click the button to proceed with the sending.  