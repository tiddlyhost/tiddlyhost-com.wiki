You can use TiddlyWiki 5.1.23 instead of the 5.1.24 prerelease, but there's some extra steps needed.

### Procedure

1. Download a 5.1.23 empty file (optional).
    * (Skip this if you have a existing TiddlyWiki file you want to upload.)
    * Click "Download" at [GettingStarted](https://tiddlywiki.com/#GettingStarted), or use curl, e.g:
````
    curl -s https://tiddlywiki.com/empty.html -o newsite.html
````
2. Login to Tiddlyhost and create a [new site](https://tiddlyhost.com/sites/new) as per usual.

1. From the "Actions" menu, select "Upload".

1. Click, "Choose file..." and find the empty you just downloaded, or the existing 5.1.23 or earlier TiddlyWiki file you want to upload.

1. Click "Upload" file, and you should be taken back to the sites list.

1. Click on your new site to open it, then click the gear icon to open the $:/ControlPanel tiddler.

1. Click on "Saving", then click on "TiddlySpot Saver".

1. Fill in something in the first two text fields, "Wiki Name" and "Password". It doesn't matter what you put there since the values won't be used, so just type literally anything in those two fields. 'asdf' is a good choice.

1. Click the 'Save changes' icon and confirm it works.


### Explanation

Pull request [#5455](https://github.com/Jermolene/TiddlyWiki5/pull/5455) is the reason steps 6, 7 and 8 aren't required for all newly created sites on Tiddlyhost. That change is in TiddlyWiki 5.1.24 prereleases, but not in 5.1.23, so that's the reason why Tiddlyhost uses a prerelease version currently.