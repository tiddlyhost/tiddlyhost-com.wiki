You can find the TiddlySpot Saver configuration in TiddlyWiki under the "Savers" tab in the main Control Panel. (To see what it looks like, [click here](https://tiddlywiki.com/#%24%3A%2Fcore%2Fui%2FControlPanel%2FSaving%2FTiddlySpot).)

For Tiddlyhost, the "Server URL" is the important field, but Tiddlyhost generally sets it to the correct value automatically. Note that for TiddlyWiki versions older than TW 5.2.0, you need to enter a value in both the "Wiki Name" and "Password" fields even though they are ignored, otherwise the save button won't work correctly. ([This page](https://github.com/simonbaird/tiddlyhost/wiki/Using-a-5.1.23-or-earlier-version-of-TiddlyWiki) has some more explanation about it.)

For Tiddlyspot the important fields are "Wiki Name" and the "Password". The correct server URL will be used automatically if you leave the "Server URL" field blank.

| Control Panel Field | For Tiddlyhost<br>(TW 5.2.0 and newer) | For Tiddlyhost<br>(TW 5.1.23 and older) | For Tiddlyspot | 
|-------|------------|--------------------------|--------------------------|
| Wiki Name | (ignored) | Ignored but must have a value | _**sitename**_ |
| Password  | (ignored) | Ignored but must have a value | _**site upload password**_ |
| Server URL | **https://*sitename*.tiddlyhost.com** | **https://*sitename*.tiddlyhost.com** | Leave it blank |
| Upload Filename | (ignored) | (ignored) | (ignored) |
| Upload Directory | (ignored) | (ignored) | (ignored) |
| Backup Directory | (ignored) | (ignored) | (ignored) |