The following post was originally written by an FDN user, dasein, [who may have recently passed away](http://forums.debian.net/viewtopic.php?f=3&t=137576).  dasein was instrumental to the community because of his sobering perspectives and concise yet thorough answers.  His post history would do more justice to his name than anything that could be condensed into a single blog post.  

This transcript is from a [a post he wrote in 2015](http://forums.debian.net/viewtopic.php?f=20&t=120652), when Debian began the adoption of systemd.  Through a chaos of misinformation, memes, and confirmation bias, dasein wrote this in order to challenge these faction-based "debates" (politicized, misinformed, or otherwise-unhelpful arguments) for and against systemd.  In 2018, an academic article included this conversation in an essay titled [Algorithmic Sovereignty](https://pearl.plymouth.ac.uk/bitstream/handle/10026.1/11101/2018roio10273436phd.pdf?sequence=1&isAllowed=y).

As a historian, dasein's intent to reconstruct the facts is very clear from the beginning.  The main points are as follows:
* Systemd is not an init system
* There never was a systemd debate
* The GR was not a mandate for systemd, and was nevertheless necessary
* Debian is not like other distros because only it and RedHat (systemd's developers) are the two "mothership" distros, and Debian is directly or indirectly utilized by major industries like NASA and Amazon
* The cost for maintenance, training, debugging isn't worth it for IT professionals
* systemd solves no actual problem, whereas much of the conversation is determined by casual users and hobbyists who claim it "just works" and see no reason to question it

The original post is below.  At the end of it is dasein's follow-up post, "Hoorah!!! Actual math!" which is referenced in the original post.

## Combatting revisionist history
by dasein » 2015-02-25 20:23

I'm something of a historian, I can't help but be troubled by the revisionist history I see unfolding in the aftermath of the recent controversy over systemd. So, from the “you are entitled to your own opinion, but not your own facts” department, as a kind of parting gift to this community, I'd like to do what I can to marshal what I perceive to be the pertinent facts into a single bucket.

Disclaimer: For the benefit of those who may stumble on this post without any knowledge of my feelings on the matter, it's safe to call me the original systemd hater. In fact, it was my own headlong flight from systemd that originally led me to Debian in the first place. (And depending on your POV, that may constitute Yet Another Reason to hate systemd. ;)) I make no claim nor pretense to "balance" or "fairness" regarding systemd any more than I would for, say, arsenic poisoning. My aim is to challenge and hopefully dispel certain memes that I see emerging from the systemd aftermath.

With that out of the way...

### Systemd is not an init system

If someone characterizes systemd as an “init system,” you may safely assume that s/he is either utterly clueless or deliberately obfuscating the discussion. Calling systemd an init system is like calling an automobile a cup holder. Not even Lennart Poettering pretends that systemd is anything but the “Core OS” (sic).

What systemd is is an effort to re-create large portions of existing userspace (including login, job scheduling, and networking, just to name a few) inside a single process traditionally reserved for the sole purpose of starting *nix userspace. (Just in case it isn't clear, there is a huge difference between starting userspace (init) and being userspace (systemd).)

At the end of the day, how one perceives this re-creation of existing userspace strongly influences one's reaction to systemd. There are plenty of perfectly legitimate reasons to be troubled by this re-invention of the wheel; they range from the philosophical and aesthetic, to the technical and mechanical, even the purely political and brutally practical.

And that's part of the problem when folks start to “debate” systemd. Very few folks have the chops to think about, much less talk about all of these areas simultaneously. As a result, the discussion becomes fractured and disjointed, in what is literally the textbook definition of bikeshedding. Suddenly, a talking head who's never written a line of code in his/her life offers up an authoritative-sounding-but-utterly-bogus opinion on systemd's maintainability. Add in the fact that folks on both sides (including Poettering himself) act as if name-calling is a perfectly good substitute for empirical evidence, and the “debate” becomes indistinguishable from white noise.

Speaking of noise...

### There was never a systemd debate

Debian came late to the systemd party. Systemd has been controversial since its inception in 2010. During the intervening four years, people have fled and even forked distros over systemd. By the time Debian's GR rolled around, anyone and everyone who was going to have a strong opinion about systemd already had it. Nobody was going to change their minds, thus there was no true “debate.”

We humans love to imagine that we are rational creatures, driven by logic and reason, capable of making reasoned, optimal decisions. Which is great except what we really are is short-sighted, pig-headed, and stupid. Psychology has a boatload of experiments that demonstrate that once you get to the choose-up-sides stage, then argument becomes dramatically less effective. (Google “confirmation bias” and “backfire effect” to learn more.)

### The GR was not a mandate for systemd

I have no idea where systemd fanbois get the idea that a victory lap is appropriate.

The results of the GR vote were diluted and obfuscated by two non-resolution outcomes. Of the three technologically-relevant resolutions to the GR, one was unequivocally pro-systemd, the other two were contra-systemd, differing primarily in phrasing (essentially the difference between “must not” and “should not”).

(Aside: I confess to being a “must not” guy at heart, but I grudgingly admit that those who suggest that an absolute prohibition might prove unnecessarily inflexible or self-limiting might have a valid point. Maybe. But I don't have to like doing it. :evil:)

But here's the thing, and there is just no getting around it. Once you eliminate the ass-covering "no GR required" amendment, “systemd is a bad idea, the only real question is how bad” didn't place third.

It placed first. By a substantial margin.

Conversely, “systemd is a good idea” didn't place first.

It placed last.

If this surprises you, even a little, then by all means, go look it up. And for the love of whatever you hold Sacred, refrain from uttering a single word of GR-related drivel until you do.

(Edit: My exhortation above to refrain from drivel absent sufficient research was predictably futile. So, for the benefit of those who are unable or unwilling to do the math themselves, a pre-digested version of the analysis can be found here: viewtopic.php?f=20&t=120652&p=576562#p576502)

Speaking of the GR...

### The GR was too necessary

As noted above, the only reason “systemd is a bad idea” wasn't the outcome of the GR vote is because of the “political cover” amendment that allowed “This conversation is superfluous” to pretend to be the correct answer (which it absolutely isn't).

In a dichotomous, up-or-down, yes-or-no vote (aka Option1 -vs- Option3), the Debian dev community is split 60/40 (or 40/60, depending on one's POV) on the issue of systemd. When a large plurality of your engineering team tells you that you're doing something fundamentally wrong, dismissing their concerns with “we don't need no steenkin' conversation” bespeaks a complacency bordering on negligence, all the moreso when when your actions have very, very large consequences. (Google “Challenger disaster” for more information.)

Which leads me to...

### Debian isn't other distros

Every time I see someone spout some variation of the bandwagon fallacy

, or refer to Arch as a “major” distro, I have an urge to do harm.

News flash: There is exactly one Debian, and nothing--nothing--compares to it.

NASA doesn't run Arch. Amazon and Google don't rely on Mageia.

In terms of sheer impact on both the larger LinuxSphere and the global economy, there are exactly two “major” distros: Debian and RedHat. (SUSE is a very distant third, and everything else is just noise.)

A change in Debian affects mission-critical and life-critical software across the globe, touches literally tens of thousands of organizations, and ripples through a hundred derivatives and spinoffs.

So no, it doesn't matter, not even a little, whether your desktop machine boots a few seconds faster or “seems to work ok” under systemd. The cost of downtime on a hobbyist machine is all-but-unmeasurable, whereas the cost of downtime on a scientific supercomputer is somewhere between large and catastrophic.

Speaking of costs...

### Change costs, and big change costs big

There's a reason why sysadmins in large organizations are routinely among systemd's biggest detractors.

Downtime is expensive in terms of both time and money. So is re-training. So is rewriting gigabytes of artificially-obsoleted documentation. Add them all up, factor in the associated opportunity costs, multiply by a planet's worth of installs, and before you know it, the cost to the global economy associated with systemd deployment reaches into the billions (or thousands of millions, if you prefer) of dollars/euros.

And for what exactly?

Even if systemd were a demonstrably superior technology (which it isn't), adequately spec'ed (which it isn't) elegantly designed (which it isn't), well-coded (which it isn't), properly documented (which it isn't),or developed by a responsive and responsible community with a history of delivering robust and reliable software (*cough*pulseaudio*cough*), systemd would still be at best problematic, for one simple reason: it's insanely expensive to implement, particularly given the fact that it doesn't solve any actual problem.

Insofar as I'm aware, no one has ever articulated a value proposition for systemd that addresses its implementation costs, or comes remotely close to calculating a payback period. More to the point, no one has successfully articulated any value proposition for systemd that goes beyond “it's better” or “it's more modern.”

Global warming, antibiotic resistant bacteria, oilspills, and nuclear accidents are all “modern,” but that doesn't make them good. And “better” is a meaningless term until and unless one specifies a metric or quantitative criteria that can be used to measure “better” in a systematic and reliable way. Otherwise, “new and improved!” is just marketing hype.

At the end of the day, the crux of the systemd question comes down to a matter of how much Unix one wants in one's Linux. Casual users and hobbyists probably won't care. Professionals will care deeply and passionately.

## Hoorah!!! Actual math!

_confuseling wrote:You asked if anyone wanted to see your working. Yes please._

### BACKGROUND

The GR vote was structured as a rank-ordering of five choices. These are ordinal data and need to be treated as such. To be clear: I'm saying that any attempt to demote these data to nominal, or to promote them to interval, is an act of intellectual dishonesty, deliberate or otherwise.

The five choices can be broken down into two discrete and non-overlapping subsets: three choices that take a technical position on systemd/gratuitous init coupling (S/GIC), represented as:

(1) MUST not

(2) SHOULD not

(3) MAY

And two choices that do not take a technical position, summarized as:

(4) "I don't want to talk about this."

(5) "Let's talk about this some more."

Again, each vote was a ranking of all five options, which means that each DD's vote can be represented as a vector in 5-dimensional space.

In case it isn't obvious, both #4 and #5 are identical in that they are talking about the individual's perceived need for dialog, be it further or any. But they do not affect that person's relative preferences for #1-#3. At all.

Thus #4 and #5 are said to be orthogonal to #1-#3. To build an analytical dataset, we separate out the individual's opinions about the need for dialog from his/her opinions about S/GIC (and thanks to their orthogonality, without altering the relative rankings of either subset in any way).

### CLEANUP

Now, the resulting data is going to be harder to read if we don't take a moment to re-rank the votes. Re-ranking also does not affect the data in anyway. Watch.

Take two example vectors:

12345

14532

When we separate out the editorial opinions about dialog, we are left with:

123

145

In case it isn't obvious at first glance, these two votes express identical rankings of the three technical choices (that is: MUST not/SHOULD/not/MAY). Because these data are ordinal, not interval, re-ranking the data doesn't alter the results of any appropriate analytical procedure. So our vectors now read:

123

123

tl;dr This is an entirely cosmetic change that does not affect the analysis in any way.

### Update July 2016

The original post provided a full summary of the analytical results, but lacked sufficient procedural detail to allow replication. In an effort to permit any motivated investigator to run/replicate this analysis, the following portion of this post has been updated and expanded.

NOTE: Small differences in inclusion/exclusion criteria have altered the total count of votes slightly. But the results remain unaffected.

Begin updated content

A total of 483 GR votes were cast, but not all of those votes are analytically usable.

Examples of unusable votes include:

- Votes that "ranked" multiple technical choices identically. (A "vote" for everything is the same as a "vote" for nothing.)

- Votes that failed to assign an explicit rank to each of the three technical choices (rendering ordinal analysis impossible).

    NOTE: Although some might argue that "no vote" is basically the same as "low vote," replicable analysis is not and cannot be based on individual claims of clairvoyance. If the person actually casting the vote can't be bothered to express a simple, clear preference among three distinct choices, then there's really no point in trying to guess what s/he "really" meant, much less in trying to compare, for instance, a 42413 vote to a -2213 vote.

In all, some 125 of the GR votes (26% of the total) were unusable under these criteria.

ON WITH THE SHOW

The easiest way (at least for me) to think about the re-ranked data is as a series of three-digit codes that tells us the individual voter's preference among the three technical options.

Each digit of the 3-digit code represents the individual's preference among the three alternatives. The first digit position is the relative ranking of "MUST not," the second digit is the relative ranking of "SHOULD not," and the third digit is the ranking for "MAY." So a code of 123 would correspond to an extreme contra-S/GIC position (MUST not/SHOULD not/MAY), and a code of 321 would represent the opposite pole (MAY/SHOULD not/MUST not).

Aside: In case it's not obvious, we've just seamlessly deobfuscated the data by reducing what was once a huge 5-D matrix down to a handful of discrete points. Dimensionality reduction is a fascinating topic for anyone who's actually enjoying reading this.

Okay, so there are six possible "states" for each vote, but some of those "states" seem nonsensical or contradictory on their face. For example, a vote of either 132 (MUST not/MAY/SHOULD not) or 231 (MAY/MUST not/SHOULD not) would seem to be best explained by a typo. Happily, these contradictions occur in only 8 votes (6 for 132 and 2 for 231); because they are so few in number, the 8 affected data points may be included in or excluded from the analysis without affecting the ultimate results. (For simplicity's sake, this analysis excludes these 8 points.)

Ultimately, the 350 votes in the analytical dataset can be represented using the remaining four points. Let's have a look:

Image

As I've grown tired of repeating, the two "extremes" (the ??3s and the ??1s) are easily visible in the data, and they are nearly identical in size. They serve mostly just to cancel each other out. As is often the case in political elections, it's the folks in the middle who end up making the decision.

In this instance, those "moderates" are the 312s: folks who think that S/GIC is a Genuinely Bad Idea, but who simultaneously think that a(ny) blanket prohibition is also a Genuinely Bad Idea. (In my current mood, I do not concede their point, not even grudgingly.)

But here's the thing and there's just no getting around it: the 312s chose SHOULD NOT as their first choice. They pointedly and explicitly say that S/GIC is a bad idea, their only quibble is over Just How Bad.

To recap the quote from above:

    The 312's basically wrote:...a requirement for a non-default init system will mean the software will be unusable for most Debian users and should normally be avoided.
    (Emphasis added)

"This a bad idea and should be avoided in all but the most exceptional circumstances" is in no way a pro-S/GIC stance, nor is it even slightly equivocal on the question. And any

attempt to suggest otherwise is nothing less than an egregious attempt to distort/misrepresent the historical facts. And that's exactly what this thread exists to combat.

On technical merits, S/GIC lost, 206-to-144. Really. Which is precisely why "we don't even need to talk about this" was pure cowardice. QE-friggin-D

Thus endeth the lesson.

End updated content

Now, @confuseling, for the third time... about that billion-dollar value proposition? I think I've been pretty patient about it. But it has been over a month since I first asked, and it's getting to the point where continued lack of response seems like you tacitly admitting that, y'know, there isn't one. Maybe publish your current draft just to shut me up. Or hey, point me to a quantitative cost justification published/produced by someone else. I just want to see the data, I'm not picky about authorship.

(Sincere and legitimate analytical questions responded to. Trolling of any stripe pointedly ignored.)

Edit: For the benefit of folks who popped into this post from the link I added to the initial post, here's a handy "return" link back: viewtopic.php?f=20&t=120652#p570367