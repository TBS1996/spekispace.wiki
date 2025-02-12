# Pre-release goals

stuff i should do before i "publish" this app 

- make certain cards trivial, like instances of certain classes
- make dependency removal more intuitive, not accidentally clicking it away
- fix dependency removal
- custom question format for instances
- add filter cards thing to browsepage
- sort on browsepage
- move x to left
- firebaseprovider use online timestamp for current_time
- fix bug where card reference dont show up sometimes in cardviewer
- if too many dependencies of a card in graphview, instead of render, just show like e.g. "100+" on a node and if you press it, it'll open a browse page with all the dependencies listed there.
- make collections pretty
- hide suspended cards when searching
+ delete dependency from review page, like an X on the list



## done

- suspend cards
- fix deleted bugs?
- suspend from review
- collections 
- remove all dependencies and dependents of a card in the cache on persist() call
- audio


## maybe-post-release

make cardprovider generic over Clone + AsRef wrapper, so it can get you signals instead of arcs directly

# post-release goals

- see previous reviews on card
- attributes
- links embedded in text
- desktop version
- priorities
- firestore backups
- symlink, if you wanna merge a card to another one, turn one card into a symlink to the other card lol. 
- add sorter stuff (mentioned above)
- extract provider trait to separate crate, not mentioning speki there
- proper healthcheck stuff
- timeseries for syncing upstream, so we don't need to read entire user dir to find out which stuff are modified after given timestamp
- graphview edges should be diff based on relationship (subclass, instance..)
- make provider into stream, so no need to wait until all is loaded before you get items
- natively support composite items in the provider trait (like how card is RawCard, Metadata, and Reviews)
- tag for a card having all its dependencies in order and stuff (so like, even more finished than finished)
- singleton item stuff. maybe just use normal Item but hardcode ID to be nill lol
- [[notes]]
- reverse card button, where the other one is a reference to the first one
