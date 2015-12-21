### Soltra

**Note: If a Soltra Edge client polls a feed that contains any duplicate STIX Observable IDs, it will return an error and be unsuccessful. Ensure that no duplicates exist for the feed that you are polling. This is typically left to O&M or systems administrators of the FLAREsuite environment.**
##### Configuring certificates for the Soltra client 
1.
##### Adding the FLARE server 'site'
1. Log-in to the Soltra Edge GUI using your log-in credentials.
2. Navigate to Admin > Sites. 
3. Click 'add', and fill out the appropriate information. 'Login' should be left blank, as you will be using Two-Way SSL to connect to FLAREsuite. The FLARE discovery URL endpoint should look something like `.../flare/taxii11/discovery`. Finish by pressing 'Add Site'. 
4. Click on the site you just created. A TAXII Discovery Request will automatically be sent to the URL, and you should see a list of collections.

If you do not see a list of collections, attempt to resend the Discovery Request by pressing the 'resend' button. If this results in a failure, ensure that the SSL configuration has been correctly configured.
##### Configuring feeds
1. Click the site that has been created for FLARE.
2. For a feed that you wish to poll data from, press the '+' to the right of that feed.
3. Choose an option from the given options. Periodic will occur every `x` number of minutes. Wall-Clock will similarly poll every `x` number of minutes. Manual will require a user to press the poll request button when they would like to poll.
4. Once the feed has been configured, click on it.
5. Click the 'Options' tab. Copy the subscription ID given by the FLAREsuite administrator, and paste into the Subscription ID field. Finish by pressing 'Update'.
6. The feed should now be configured for polling, and any subsequent poll requests should return a 'Success', and log the number of content blocks received.

Polling manually will initially poll from the 'Sync Start' timestamp, to the current time's timestamp. Polling will advance to the current time, grabbing all content that occurred within that segment. Each subsequent poll will use the last time a manual poll was submitted as its beginning timestamp, and the current time as its ending timestamp. 

##### Additional functionality

For additional functionality, please consult the appropriate Soltra Edge documentation that matches the version you are using. 