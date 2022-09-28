### What is Tiddlyhost?

It's a web site, at [tiddlyhost.com](https://tiddlyhost.com/), where you can easily create public or private TiddlyWikis with a working save button, and also it's a name for the application that runs on that web site and its source code.

### Why?

There are many ways to set up TiddlyWiki so you can conveniently save, but in general the listed methods are complicated, require installing additional software, and they are sometimes buggy, unsupported, and not well documented. This leads to a bad user experience. Also, because there are so many options it's hard for new users to choose where to start. Tiddlyhost aims to be a solution for that problem. I'd like it to become the default best way to introduce TiddlyWiki to a new user, particularly if they're not already experienced hackers.

### What is TiddlyWiki?

It's a personal, extensible and customizable wiki written in JavaScript. See [tiddlywiki.com](https://tiddlywiki.com/) for more details.

### Will I be 'locked in'?

No. A Tiddlyhost TiddlyWiki is a standard TiddlyWiki. You will always be able to download it and do whatever you want with it.

### Can I upload my own existing TiddlyWiki file?

Yes.

However, if the TiddlyWiki version is older than 5.2.0 there are some extra steps to make it work. (See the next FAQ for details.)

### Can I use TiddlyWiki 5.1.23 or older?

You can. See [Using a 5.1.23 or earlier version of TiddlyWiki](Using-a-5.1.23-or-earlier-version-of-TiddlyWiki) for details.

### How can I upgrade my site to a newer version of TiddlyWiki?

* Download your site via the "Actions" menu at [Tiddlyhost](https://tiddlyhost.com/).
* Follow the instructions at https://tiddlywiki.com/upgrade.html to upgrade.
* Confirm the new upgraded html file works okay by opening it in your browser.
* Upload the new file to your site via the "Actions" menu at [Tiddlyhost](https://tiddlyhost.com/).

There's a more detailed guide at [Upgrading your site to the latest version of TiddlyWiki](Upgrading-your-site-to-the-latest-version-of-TiddlyWiki).

### Where can I report problems?

Create [an issue](/simonbaird/tiddlyhost/issues) in Github or [send an email](mailto:simon.baird@gmail.com).

### I signed up but I didn't receive a signup confirmation email

It's possible the signup confirmation email is being classified as spam and either rejected by your email server, or filtered into the spam folder by your email client. FYI the signup confirmation email will be send with a from address of `tiddlyhost@gmail.com`.

If you have spam filtering problems you really can't avoid, [email me](mailto:simon.baird@gmail.com) and I'll see what I can do to get you your confirmation code.

### Why can't I permanently set the autosave option?

See the [explanation here](/simonbaird/tiddlyhost/issues/133).

### How should the "TiddlySpot Saver" be configured for Tiddlyhost and for Tiddlyspot

See [TiddlySpot Saver configuration](TiddlySpot-Saver-configuration-for-Tiddlyhost-and-Tiddlyspot).

(Note that for Tiddlyhost sites, you shouldn't need to worry about it since Tiddlyhost will set it for you automatically.)

### Can I contribute code or feature suggestions?

Sure.

### Is Tiddlyhost free?

For now, yes.

### Will it always be free?

Hosting Tiddlyhost costs money. Maintaining and supporting Tiddlyhost takes time and effort. For that reason I'd like to make Tiddlyhost a "freemium" service, with a free option, but also with some paid options. How that works is yet to be determined.

### Can I create my own version of Tiddlyhost?

Yes.

### Can you help me with that?

I'll do my best to answer questions, but you're going to need to have some experience with building and deploying web applications. My intention is to write some docs on how to do it, but it won't be soon. See also [#23](/simonbaird/tiddlyhost/issues/23).

If you just want to run Tiddlyhost on your local workstation, then following the steps in the README.md should get you there.

### ~~Will~~ Does Tiddlyhost support TiddlyWiki Classic?

~~Maybe~~. ~~Mostly~~. Yes, though very old TiddlyWikis with the older "storeArea" format won't work. See also [#83](/simonbaird/tiddlyhost/issues/83).

### Will Tiddlyspot come back like it was before with 'save to web' support?

~~No~~. ~~Maybe~~. Yes, it's back. See [details here](https://tiddlyspot.blogspot.com/2021/03/tiddlyspot-save-to-web-is-back.html).

### What does it mean to "claim" a Tiddlyspot site

Tiddlyhost users can "claim" a Tiddlyspot site if they know the password. Once you claim a site you will have the ability to:

* See it in your site list
* Set it to public or private
* Change the password
* List it in the Tiddlyspot Hub
* Add tags and a description
* (In future) Delete it

### What about the jsMath plugin for Tiddlyspot sites?

It's works now also.

### Can I write a script to regularly backup my site?

You can. See [here](https://github.com/simonbaird/tiddlyhost/blob/main/examples/thost-downloader) for an example.

### This is cool, can I buy you a coffee/help out with hosting bills/show my support?

You can donate via Paypal or sponsor via Github Sponsors. See the details [here](https://tiddlyhost.com/donate).

In future you may be able to donate via other methods, or pay for a Tiddlyhost subscription.

### What if I don't have a PayPal account or a Github Sponsor account?

I think you can still donate with a credit card without signing up for a PayPal account. I'm not sure about Github.

### Are there any other ways to help or show support?

* Delete old sites if you're not using them.
* Don't embed large media files in your site. Tiddlyhost will struggle with very large TiddlyWiki files.
* Report bugs or suggest ideas. (See above for how to do it.)
* Review the [issue list](/simonbaird/tiddlyhost/issues) and contribute to discussions there.
* Follow the [Tiddlyspot Blog](https://tiddlyspot.blogspot.com/).
* Follow [Tiddlyhost on Twitter](https://twitter.com/tiddlyhost).
* Join the [TiddlyWiki Google Group/Mailing List](https://groups.google.com/g/tiddlywiki) and participate in Tiddlyhost related discussions there.
* Tell your friends about Tiddlyhost.