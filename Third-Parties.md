#### Soltra
##### Configuring certificates for the Soltra client 
1.
##### Adding the FLARE server 'site'
1. Log-in to the Soltra Edge GUI using your log-in credentials.
2. Navigate to Admin > Sites. 
3. Click 'add', and fill out the appropriate information. 'Login' should be left blank, as you will be using Two-Way SSL to connect to FLAREsuite. The FLARE discovery URL endpoint should look something like `.../flare/taxii11/discovery`. Finish by pressing 'Add Site'. 
4. Click on the site you just created. A TAXII Discovery Request will automatically be sent to the URL, and you should see a list of collections.

If you do not see a list of collections, attempt to resend the Discovery Request by pressing the 'resend' button. If this results in a failure, ensure that the SSL configuration has been correctly configured.
