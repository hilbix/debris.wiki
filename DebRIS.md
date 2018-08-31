If you look at the network graph, I started and re-started this thing over and over again.  And these are only which are in `git`.  Some were in CVS and never were published, there were ideas in Python and pure `bash`.

All failed.  Why?  Because it is far too complex to do such a beast from scratch.

Hence I downsized it now.

- DebRIS just becomes a tool which is able to transpraently run commands on a remote.
- No communication skills by itself.
- Easy and clean command structure.
- No complex background threads or some multiple client/server model.

It just becomes a toolbox to do one thing, and do it right.  With everything included which is missing elsewhere.  And everything missing, which already can be provided by something else.

It will not start perfect.  Moreover, it will start with unsolved Bugs.
But I hope, this way, it will offer some new functionality which was not there.

## Why?

My problem is, that I want to do things slowly.  So setup of a machine might take .. years!

Also I want to do it step by step.  Such that I can do it in the background in my spare time.  (There is not much!)

And I want to do it repeatedly.  This means, if I came vom A to D, I want to repeat this steps, mostly automatic.

So we have 3 goals:  Slow, step-by-step and repeatable.  In a world, which evolves faster than lightspeed.

- `ssh` is entirely not up to the task, as I never saw an `ssh` session which survives network and power outages.  When I write years I mean years!
- `mosh` is entirely not up to the task, because it does not support tunnelling.  You cannot keep some socket open this way.
- Puppet is a framework.  It does not allow things to be done step-by-step.  It is extremely powerful, but it is extremely complicated to even express the simplest things.  Puppet is good if you have some hundreds of machines with some then different setups and want to rollout and scale them to infinity.  But it is lame if you want to have a dozen machine, with double-so-many setups, each.  YKWIM.  Also there is some hen-egg problem with Puppet, as it is not easy to bootstrap.

Speaking about bootstrapping and hen-egg.  If you look to things like OpenCV they want to have some infrastructure.  And where does this infrastructure come from?  What if you have 7 Machines from 10 ISPs spreaded over 12 countries?  All with different and incompatible API, all with their own setup and support.

That's quite normal.  And it even gets worse.

Hence, I need someting reliable.  Which still works when everything else breaks.

This is why I need DebRIS.  And now you also know, where it got it's name from.
