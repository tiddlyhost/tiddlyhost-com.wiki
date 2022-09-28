# 1. Download your site

* Make sure you're logged in to Tiddlyhost, the click "Home" to view your [sites list](https://tiddlyhost.com/sites).
* Find the site you want to upgrade and click its "..." actions menu and select "Download".
* Identify where the downloaded file was saved. (Usually it's in your "Downloads" directory but it depends on how your browser is configured.)

# 2. Upgrade the downloaded TiddlyWiki file

* Visit https://tiddlywiki.com/upgrade.html
* Click the big button to upload your TiddlyWiki
* Find the TiddlyWiki file you downloaded in step 1 and select it
* Review the list of tiddlers being imported. (I think it's generally safe to leave the default selections as they are.)
* Click the "Upgrade" button
* Click the green "Saved upgraded TiddlyWiki button" which should download a new file called "upgrade.html".
* Identify where that file was downloaded to. (Once again it's usually the "Downloads" directory.)

# 3. Verify the upgrade

* Open the upgrade.html file and make sure it works as expected. (It should usually work, but it's sensible to test it. There might be plugin or other compatibility problems, so it's worthwhile checking.)

# 4. Upload the new TiddlyWiki file to your Tiddlyhost site

* Back on the [sites list](https://tiddlyhost.com/sites), find the site your upgrading, click the "..." actions menu and select "Upload".
* Click the "Choose file to upload" button and select the new "upgrade.html" that you verified in step 3.
* Click the "Upload file" button and "Ok" to confirm.

# 5. Reload and save to confirm everything is working

* View your newly upgraded site online at its usual Tiddlyhost url. (Make sure you hit reload to ensure you have the latest freshly updated version.)
* Optionally you can confirm the TiddlyWiki version by putting `<<version>>` inside a tiddler.
* Click the save button and confirm it saves as per usual.
* (In the unlikely event that something is broken at this point, you can restore the previous version of your site by redoing the upload step and selecting the originally downloaded TiddlyWiki file instead of the upgraded one.)