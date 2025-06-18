<details open><summary><h4>What is Tiddlyhost?</h4></summary>

It's a web site, at [tiddlyhost.com](https://tiddlyhost.com/), where you can easily create public or private TiddlyWikis with reliable saving. It's also the name of the web application that runs on that web site, and its source code.

</details>
<details open><summary><h4>Why?</h4></summary>

There are many ways to set up TiddlyWiki so you can conveniently save, but in general the methods are inconvenient, complicated, or require installing additional software, which is sometimes buggy, unsupported, and not well documented. This leads to a bad user experience which can turn people away from TiddlyWiki. Also, because there are so many options, it's hard for potential new TiddlyWiki users to know where to start. Tiddlyhost aims to be a solution for these problems by providing a simple, reliable, easy to understand way to get started with TiddlyWiki.

</details>
<details><summary><h4>What about experienced hackers though?</h4></summary>

Even if you do have the know-how and patience to get one of the many TiddlyWiki save methods working, you might still find some use for a simple, reliable, hosting service to create, access, and save your TiddlyWikis across multiple devices, and to share your creations via the [Explore Page](https://tiddlyhost.com/hub).

</details>
<details><summary><h4>What is TiddlyWiki?</h4></summary>

TiddlyWiki is the highly popular, personal, extensible and customizable wiki written in JavaScript. See [tiddlywiki.com](https://tiddlywiki.com/) for more details.

</details>
<details><summary><h4>What is Feather Wiki?</h4></summary>

Feather Wiki is a new TiddlyWiki-style wiki launched in May 2022. From the [about page](https://feather.wiki/?page=about):
> ...like TiddlyWiki but with the smallest file size possible and a style more reminiscent of certain other popular wikis.

Feather Wiki is around one 40th the size of TiddlyWiki - 56 KB vs 2300 KB - and has an impressive feature list including Markdown and WYSIWYG editing. I think it has enormous potential, which is why I'm super happy about being able to support it on Tiddlyhost.

</details>
<details><summary><h4>Will I be 'locked in'?</h4></summary>

No. A Tiddlyhost TiddlyWiki is a standard TiddlyWiki. You will always be able to download it and do whatever you want with it.

</details>
<details><summary><h4>Can I upload my own existing TiddlyWiki file?</h4></summary>

Yes.

However, if the TiddlyWiki version is older than 5.2.0 there are some extra steps to make it work. (See the next FAQ for details.)

</details>
<details><summary><h4>Can I use TiddlyWiki 5.1.23 or older?</h4></summary>

You can. See [Using a 5.1.23 or earlier version of TiddlyWiki](Using-a-5.1.23-or-earlier-version-of-TiddlyWiki) for details.

</details>
<details><summary><h4>How can I upgrade my site to a newer version of TiddlyWiki?</h4></summary>

See [Upgrading your site to the latest version of TiddlyWiki](Upgrading-your-site-to-the-latest-version-of-TiddlyWiki).

</details>
<details><summary><h4>Where can I report problems?</h4></summary>

Create [an issue](/simonbaird/tiddlyhost/issues) in Github or [send an email](mailto:simon.baird@gmail.com).

</details>
<details><summary><h4>I signed up but I didn't receive a signup confirmation email</h4></summary>

It's possible the signup confirmation email is being classified as spam and either rejected by your email server, or filtered into the spam folder by your email client. FYI the signup confirmation email will be send with a from address of `tiddlyhost@gmail.com`.

If you have spam filtering problems you really can't avoid, [email me](mailto:simon.baird@gmail.com) and I'll see what I can do to get you your confirmation code.

</details>
<details><summary><h4>Why can't I permanently set the autosave option?</h4></summary>

"Self-contained", internal core TiddlyWikis do not allow autosave to be set permanently, however "external core" TiddlyWikis do allow it.  See the [explanation here](/simonbaird/tiddlyhost/issues/133) and [this forum post](https://talk.tiddlywiki.org/t/tiddlyhost-and-autosave/8010).

</details>
<details><summary><h4>Can I share my prefered TiddlyWiki setup as a template for other users?</h4></summary>

See [Sharing your customized TiddlyWiki "edition" as a template on Tiddlyhost](Sharing-your-customized-TiddlyWiki-"edition"-as-a-template).

</details>
<details><summary><h4>How should the "TiddlySpot Saver" be configured for Tiddlyhost and for Tiddlyspot</h4></summary>

See [TiddlySpot Saver configuration](TiddlySpot-Saver-configuration-for-Tiddlyhost-and-Tiddlyspot).

(Note that for Tiddlyhost sites, you shouldn't need to worry about it since Tiddlyhost will set it for you automatically.)

</details>
<details><summary><h4>What is the "put" saver and how does it differ from the "upload" saver?</h4></summary>

See [About the two different save methods](About-the-two-different-save-methods).

</details>
<details><summary><h4>Can I contribute code or feature suggestions?</h4></summary>

Sure.

</details>
<details><summary><h4>Is Tiddlyhost free?</h4></summary>

For now, yes.

</details>
<details><summary><h4>Will it always be free?</h4></summary>

Hosting Tiddlyhost costs money. Maintaining and supporting Tiddlyhost takes time and effort. For that reason I'd like to make Tiddlyhost a "freemium" service, with a free option, but also with some paid options. I'm working on this currently, so expect more details and a launch of some sort in 2023.

Update: There is now a subscription option for Tiddlyhost, see [this announcement](https://tiddlyspot.blogspot.com/2023/04/launching-tiddlyhost-standard-plan.html) and the [pricing details](https://tiddlyhost.com/pricing).

</details>
<details><summary><h4>Can I create my own version of Tiddlyhost?</h4></summary>

Yes.

</details>
<details><summary><h4>Can you help me with that?</h4></summary>

I'll do my best to answer questions, but you're going to need to have some experience with building and deploying web applications. My intention is to write some docs on how to do it, but it won't be soon. See also [#23](/simonbaird/tiddlyhost/issues/23).

If you just want to run Tiddlyhost on your laptop or local workstation, then following the steps in the README.md should get you there.

</details>
<details><summary><h4><strike>Will</strike> Does Tiddlyhost support TiddlyWiki Classic?</h4></summary>

~~Maybe~~. ~~Mostly~~. Yes, though very old TiddlyWikis with the older "storeArea" format won't work. See also [#83](/simonbaird/tiddlyhost/issues/83).

</details>
<details><summary><h4>Will Tiddlyspot come back like it was before with 'save to web' support?</h4></summary>

~~No~~. ~~Maybe~~. Yes, it's back. See [details here](https://tiddlyspot.blogspot.com/2021/03/tiddlyspot-save-to-web-is-back.html).

</details>
<details><summary><h4>What does it mean to "claim" a Tiddlyspot site</h4></summary>

Tiddlyhost users can "claim" a Tiddlyspot site if they know the password. Once you claim a site you will have the ability to:

* See it in your site list
* Set it to public or private
* Change the password
* List it on the Tiddlyhost Explore page
* Add tags and a description
* Delete it
* Redirect its traffic to one of your Tiddlyhost sites

</details>
<details><summary><h4>What about the jsMath plugin for Tiddlyspot sites running TiddlyWiki Classic?</h4></summary>

It works now also.

</details>
<details><summary><h4>What does "external core" and can I use external core TiddlyWiki?</h4></summary>

See [here](About-external-core-and-internal-core-TiddlyWiki) for details.

</details>
<details><summary><h4>Can I write a script to regularly backup my site?</h4></summary>

You can. See [here](https://github.com/simonbaird/tiddlyhost/blob/main/examples/thost-downloader) for an example.

</details>
<details><summary><h4>Can I write a script to update my site?</h4></summary>

You can. See more details at [Saving to a Tiddlyhost site with a command line script](Saving-to-a-Tiddlyhost-site-with-a-command-line-script).

</details>
<details><summary><h4>Is there a way to access my tiddler data directly?</h4></summary>

See [Accessing Tiddlyhost data as JSON](Accessing-Tiddlyhost-data-as-JSON).

</details>
<details><summary><h4>This is cool, can I buy you a coffee/help out with hosting bills/show my support?</h4></summary>

You can donate via Paypal, Github Sponsors or Buy Me a Coffee. See the details [here](https://tiddlyhost.com/donate).

You can also support Tiddlyhost by paying for a Tiddlyhost [subscription](https://tiddlyhost.com/pricing), which will also unlock some functionality not available in the free version of Tiddlyhost.

</details>
<details><summary><h4>Are there any other ways to help or show support?</h4></summary>

* Delete old sites if you're not using them since it helps reduce storage requirements.
* Don't embed large media files in your site since it creates very large TiddlyWiki files that cause problems for Tiddlyhost.
* Report bugs or suggest ideas. (See above for how to do it.)
* Review the [issue list](/simonbaird/tiddlyhost/issues) and contribute to discussions there.
* Follow the [Tiddlyspot Blog](https://tiddlyspot.blogspot.com/).
* Follow [Tiddlyhost on Twitter](https://twitter.com/tiddlyhost).
* Join the [TiddlyWiki 5 Discourse](https://talk.tiddlywiki.org/) or the [TiddlyWiki Google Group/Mailing List](https://groups.google.com/g/tiddlywiki) and participate in [Tiddlyhost related discussions](https://talk.tiddlywiki.org/tag/tiddlyhost) there.
* Tell your friends about Tiddlyhost.
* [Email me](mailto:simon.baird@gmail.com) some feedback.

</details>
