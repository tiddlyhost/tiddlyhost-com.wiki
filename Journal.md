### Oct 6, 2021

#### What's new

* We're now using the newly released TiddlyWiki 5.2.0 for new sites, (which I'm happy about since up until now we were using an unstable prerelease build of TiddlyWiki).
* An updated [FAQ](FAQ) which describes how to upgrade sites to the latest version of TiddlyWiki.
* You can now change the site password for your claimed legacy Tiddlyspot sites.
* Some miscellaneous hub improvements.

#### Stats

We now have roughly:
* 2000 Tiddlyhost sites
* 7800 Tiddlyspot sites (of the 100,000 ever created)
    * 200 of which have been updated at least once
    * 140 of which have been "claimed" by a Tiddlyhost user
* 350 [MAUs](https://en.wikipedia.org/wiki/Active_users)
* 130 WAUs
* [93 open issues](https://github.com/simonbaird/tiddlyhost/issues) and [86 closed](https://github.com/simonbaird/tiddlyhost/issues?q=is%3Aissue+is%3Aclosed)

### Apr 24, 2021

#### What's new

* Tiddlyhost is now officially listed as a saving option [on TiddlyWiki.com](https://tiddlywiki.com/#Saving%20on%20TiddlyHost)!
* Some [new docs](TiddlySpot-Saver-configuration-for-Tiddlyhost-and-Tiddlyspot) which explain how the "TiddlySpot Saver" configuration works look for Tiddlyhost and Tiddlyspot.
* The TW Classic jsMath plugin is fixed for old Tiddlyspot sites that used it.
* Under-the-hood stuff:
    * The nginx web front end now serves rails static assets directly.
    * Sites are now stored (zlib) compressed.
    * Some caching with memcached.

### Apr 14, 2021

#### What's new

* Tags and description for your claimed Tiddlyspot sites
* Tiddlyspot sites in the Hub
* New URLs for using tiddler data externally, in particular:
    * [`https://<sitename>.tiddlyhost.com/tiddlers.json`](https://simon.tiddlyhost.com/tiddlers.json?pretty=1)
    * [`https://<sitename>.tiddlyhost.com/text/<tiddlername>.tid`](https://simon.tiddlyhost.com/text/About%20Tiddlyhost.tid)
    * (Click the above links to see an example.)
* CORS headers for those URLs so data can be fetched cross-domain
* A brand new [About page](https://tiddlyhost.com/about)
* A new user menu incorporating the logout button
* Sort hub sites by [recently updated](https://tiddlyhost.com/hub?s=u)
* Remember sort option when clicking users and tags in the hub
* Some improvements to the site settings edit form

#### Some stats

We now have roughly:
* 500 sites
* 5000 Tiddlyspot sites
* 250 [MAUs](https://en.wikipedia.org/wiki/Active_users)
* 65 WAUs
* [68 open issues](https://github.com/simonbaird/tiddlyhost/issues) and [60 closed](https://github.com/simonbaird/tiddlyhost/issues?q=is%3Aissue+is%3Aclosed)


#### Current focus

Let's see... Probably [#87](https://github.com/simonbaird/tiddlyhost/issues/87) and [#3](https://github.com/simonbaird/tiddlyhost/issues/3).

---
### Mar 26, 2021

Tiddlyspot "save to web" is back!

_How is it possible?!_

Tiddlyhost has taken over the tiddlyspot.com domain name and now serves all the old Tiddlyspot sites, with "save to web" support just like the old days. Try it and [let me know](https://github.com/simonbaird/tiddlyhost/wiki/FAQ#where-can-i-report-problems) if you have problems.

Tiddlyspot saving is user/password based and doesn't require a Tiddlyhost account or a login, but if you do have a Tiddlyhost account you can claim ownership of a Tiddlyspot site. This lets you see it in your sites list, and (in future) will let you do things like change the password, and maybe some other stuff I won't mention just yet.

_But really, how?_

See [this PR](https://github.com/simonbaird/tiddlyhost/pull/100) if you really want to know.

---
### Mar 10, 2021

What's new:
* TiddlyWiki Classic support.
* Support for uploading an existing TiddlyWiki.
* A [guide on how to upload an existing TiddlyWiki](Using-a-5.1.23-or-earlier-version-of-TiddlyWiki), especially if it's 5.1.23 or older.
* A fix/workaround for accessing the 5.1.23 plugin library.

Current focus:
* How do I create a plugin? (A lot has changed since the old days. I have some learning to do.)

---
### Feb 23, 2021

Hub related updates:
* Clickable tags. [Example](https://tiddlyhost.com/hub/tag/demo).
* Clickable usernames. [Example](https://tiddlyhost.com/hub/user/Simon).
Note: This requires adding a username to your account, which you can do [here](https://tiddlyhost.com/users/edit).
* Gravatar profile pics
Note: This is off by default, but you can enable it [here](https://tiddlyhost.com/users/edit).
* Searching. [Example](https://tiddlyhost.com/hub?q=test).
* Sorting, by name or view count. [Example](https://tiddlyhost.com/hub?s=n).

Site related updates:
* Renaming sites no longer breaks saving
* A download button
* View counts

Meta:
* Not sure if I'll continue to maintain this journal here. Perhaps it could move to a TiddlyWiki, along with the FAQ.
* I guess some of the above items aren't all that new since I mentioned them below already.

Stats:
* So far we have 74 active users (for some definition of active), and 88 sites.
* There are currently 41 open issues, and 12 closed.

---
### Feb 18, 2021

According to [this blog post](http://tiddlyspot.blogspot.com/2021/02/announcing-tiddlyhostcom.html), we've launched. The "hub" is somewhat experimental, but I think it has some potential.

Recent new features:
* Site view counters
* A download link
* Clickable tags

---
### Feb 12, 2021

[Let's Encrypt](https://letsencrypt.org/) is awesome. We're live! See
[31e9371](/simonbaird/tiddlyhost/commit/31e9371e7795a4b7bd10cae52e52b340d6fdf933)
for more details.

I'm not sure if it's production ready yet, so let's proceed slowly until I have
a better idea how stable things are on the current hosting solution.

---
### Jan 03, 2021

(From original [README.md](/simonbaird/tiddlyhost/commit/bc00a30a4f2b8890cd0ff0101ed9ecf2cd56682a))

Rough plan:                                                                                                                                                                                                                    
* Should be 100% containerized from the start
* Should use SSL from the start
* Will use Rails, for better or for worse
* Should have a serious deploy process (somehow)
* Should support subscription billing for users (somehow)
* Use S3 for saving Tiddlywiki files (probably)