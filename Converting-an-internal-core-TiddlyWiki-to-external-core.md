This process is unforgiving of mistakes, so be careful, and remember to make a backup of your site before you begin in case something goes wrong.

Note that this requires that your site's TiddlyWiki version is supported on Tiddlyhost, and it's not a "prerelease" TiddlyWiki version.

1. Find the shadow tiddler called `$:/config/SaveWikiButton/Template`. You can get to it via the "More" tab. Click "Shadows", scroll down until you find it, then click to open.

2. Update that shadow tiddler and carefully replace its contents with the following:

```
$:/core/save/offline-external-js
```

3. Once the shadow tiddler is updated, save the TiddlyWiki and then reload it. Your site should now be converted to an external core TiddlyWiki. You can confirm it by doing a "view source", or by reloading your Tiddlyhost sites list and checking its "kind" and its "size", (which should be much smaller than it was previously).