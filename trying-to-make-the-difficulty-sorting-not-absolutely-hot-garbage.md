literally like 90% of the reason i'm modding osu is to get rid of the absolute asinine difficulty sorting it is so dum omg


like

okay
background: osu by default has sensible difficulty sorting, that is to say it _sorts by difficulty_
whereas osu!lazer, the next major update to osu, does _not_ have sensible difficulty sorting

instead, osu!lazer sorts by _maximum_ difficulty, which for a new player(whaddup) is absolutely useless

what do i mean?

here's a unsorted list of 10 names:

James

Alex


Amber

Richard

Alisia

Mortimer

Xavier

Jessica

Sam

Zebra


Here is how osu's difficulty sorting would sort the names:

Alex

Alisia

Amber

James

Jessica

Mortimer

Richard

Sam

Xavier

Zebra

Makes sense, right? Perfectly sorted, i can go straight to the names with an A or names with a J and so on

Here is how osu!lazer's difficulty sorting would sort the same names:

Amber

Richard

Alisia

Sam

James

Jessica

Mortimer

Alex

Xavier

Zebra

You see the problem? Sorting by maximum letter just scatters any name with an A and makes this list useless for anyone trying to find an A name
which means that anyone actually trying to find A because they know they can play A has to _seriously_ hunt for that difficulty and memorize exactly which songs they are actually able to play.

whereas in osu you just scroll until you find a song, play it, and if you pass just scroll up until you don't and inverse if you fail, this lets new players much more accurately gauge how well they can actually play, and gives a very direct list of songs just barely harder than they can play to help them improve

atleast, this is how i personally have been playing the game for the past year

![image](https://user-images.githubusercontent.com/84550797/168488121-673203a5-38fe-4a5e-bfd6-e6b37b012bf7.png)

Not manually, anyways.

I think that the easiest solution as of right now would be to basically set those number automatically based on the current selected beatmap

but to be honest its _really_ just a work around, not an actual solution that osu already solved. I shouldn't need specific menu options that i need to change each and every time to replicate behavior that osu has had forever

honestly that's something that frustrates me a bit, is that osu!lazer's code seems to have been written with _only_ song groups in mind, not individual songs that can be sorted independently.

I'm still trying what i can, but for now easier solution would be to set the star range automatically and have it togglable, because otherwise i'm gonna have to rewrite _alot_ of source code (well maybe not _alot_ alot, but still quite a decent amount) to get osu!lazer to work with independent songs in the selector

yeah that's about it, rant over