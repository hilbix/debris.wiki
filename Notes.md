DebRIS currently is not in a working state.

If you wonder why the network graph looks a bit weird:

* I am a CVS veteran.  Before CVS was available I used SCCS.  So I am used to VCS at directory and file level and traditionally avoided branching at all cost.  This is how I treat GIT currently, and well, it works, too, but looks a bit weird.

* SVN does not satisfy me (except as WebDAV file store, of course) as on the first day I used it I lost uncommited edits without seeing any warning or using any dangerous command (from my perspective).  As it does need a central server like CVS I simply do not see any improvement (except for WebDAV, of course) compared to CVS.  (I like the file level commits, and I am used to need a builtin Keyword expansion.)

* However I needed some easy way to synchronize sources on different machines.  I love to be logged into zillions of machines and usually edit everywhere in parallel.  CVS helps, but keeping a CVS server secure means to hide it from public (as it has no cryptographical background to track tampered archives), this means, I do not always have a link to it.

* What I do usually are things which can be seen by others.  I do not publish it because it is more difficult to do, as usually everything is in some unclean state, too unclean to share it.  To more easily deploy all my own tools to my servers I created my very own distribution site http://www.scylla-charybdis.com/, mainly for my own purpose, really.  As it is on a public server I decided to add signatures to each newer archive, mainly to detect if some code was not originated by me.

* However here comes GitHub.  The major hurdle in using GitHub is start to use GIT.  However I hope to be able to migrate my personal local CVS server slowly to GIT, which probably means that everything will end up on GitHub.

* GIT has a fairly good cryptographical background, that is, nobody, not even GitHub, has a way to change something which goes unnoticed.  That's the key feature why I started to use GIT and GitHub now.  Both together is better than anything I can do myself and it gets me rid from signing everything.  So it saves time and effort.  That's why.

But because old habbits die slowly it probably will take some years until I will drop my habbit to commit single files.
Also in a project like DebRIS it is common to edit one file, push it, fetch it from somewhere else, and test it on a different platform.

Putting both together you will see zillions of commit points which nearly do nothing and several junctions which obviously do not serve any purpose than raising the noise level (probably because they do not have any purpose besides me editing here and there in parallel in some chaotic way).

Welcome to the brave new world.

BTW, if you wonder what other things I do, I operate http://i2p.to/ which is an inProxy into the [I2P](http://en.wikipedia.org/wiki/I2P) network.  Eventually the code (merely an ugly bunch of scripts) of this service will show up here in a different Repository, when I find the time and when I have found out how you can bundle togehter 5 directiories which are spread all over a single server on different filesystems into one single GIT repository ;)  (Currently it's in my CVS, and CVS serves this purpose very well.)