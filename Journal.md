### Feb 18, 2021

According to [this blog post](http://tiddlyspot.blogspot.com/2021/02/announcing-tiddlyhostcom.html), we've gone live. The "hub" is somewhat experimental, but I think it has some potential.

Recent new features:
* Site view counters
* A download link
* Clickable tags

### Feb 12, 2021

[Let's Encrypt](https://letsencrypt.org/) is awesome. We're live! See
[31e9371](/simonbaird/tiddlyhost/commit/31e9371e7795a4b7bd10cae52e52b340d6fdf933)
for more details.

I'm not sure if it's production ready yet, so let's proceed slowly until I have
a better idea how stable things are on the current hosting solution.
 
### Jan 03, 2021

(From original [README.md](/simonbaird/tiddlyhost/commit/bc00a30a4f2b8890cd0ff0101ed9ecf2cd56682a))

Rough plan:                                                                                                                                                                                                                    
* Should be 100% containerized from the start
* Should use SSL from the start
* Will use Rails, for better or for worse
* Should have a serious deploy process (somehow)
* Should support subscription billing for users (somehow)
* Use S3 for saving Tiddlywiki files (probably)