You can use TiddlyWiki 5.1.23 or older instead of the default (currently 5.2.0), but there are some extra steps needed.

### Upload TiddlyWiki file

(This is just the usual way to upload to your site.)

1. (Optional). Download a 5.1.23 empty file..
    * (Skip this if you have a existing TiddlyWiki file you want to upload.)
    * Click "Download" at [GettingStarted](https://tiddlywiki.com/#GettingStarted), or use curl, e.g:
````
    curl -s https://tiddlywiki.com/empty.html -o newsite.html
````
2. Login to [Tiddlyhost](https://tiddlyhost.com/).

1. (Optional). Create a [new site](https://tiddlyhost.com/sites/new) as per usual.
    * (Skip this step if you want to upload to an already existing Tiddlyhost site.)

1. From your (new or otherwise) site's "Actions" menu, select "Upload".

1. Click, "Choose file..." and find the empty you just downloaded, or the existing 5.1.23 or earlier TiddlyWiki file you want to upload.

1. Click "Upload" file, and you should be taken back to the sites list.

### Configuration changes to support 5.1.23 TiddlyWikis

(This is what you need to do to get Tiddlyhost saves working for 5.1.23 and earlier TiddlyWikis.)

1. Click on the site to open it in a new tab, then click the gear icon to open the `$:/ControlPanel` tiddler.

1. Click the "Saving" tab, then click on the "TiddlySpot Saver" tab.

1. Fill in something in the first two text fields, "Wiki Name" and "Password". It doesn't matter what you put there since the values won't be used, so just type literally anything in those two fields.

    <sup>Your browser may give warnings about vulnerable passwords if you use something like "abc" in the password field, so it's better to type something longer and more password-y there.</sup>

1. Click the 'Save changes' icon and you should see the usual "Starting to save wiki" and the "Saved wiki" notifications.


### Explanation

Pull request [#5455](https://github.com/Jermolene/TiddlyWiki5/pull/5455) is the reason steps 7, 8 and 9 aren't required for all newly created sites on Tiddlyhost. That change is in TiddlyWiki 5.1.24 prereleases, but not in 5.1.23, so that's the reason why Tiddlyhost uses a prerelease TiddlyWiki version currently.