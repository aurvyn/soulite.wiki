# History

The **Soulite** programming language was born out of curiosity and frustration.

Its predecessor, [Soulith](https://github.com/aurvyn/Soulith), was my first experiment.
The plan was to leverage [LLVM](https://llvm.org/) and [Zig](https://ziglang.org/) to build a compiler for a language with graphic capabilities.
In hindsight, that plan was wildly shortsighted.
My lack of expertise in LLVM led Soulith towards what seemed to be a speck of light at the end of a long tunnel, but only for it to turn out to be a light bulb at a dead end.

Or rather, that's what I *imagined* the end to be, because I never got there.

At the time, I didn't know the first thing about making compilers.
My only prior experience with writing code executors was a few weeks of building an interpreter in [Racket](https://racket-lang.org/) during my freshman year of college, in a class called *Programming Language Concepts*.
Even then, my memory of it is pretty hazy; after all, I only thought of it as just a project assignment.

During my summer internship after freshman year, I had to learn [Rust](https://rust-lang.org/) and tinker with [tree-sitter](https://github.com/tree-sitter/tree-sitter).
That got me interested in the syntax of programming languages, and prompted me to wonder what an "ideal" programming language might look like.

Thus, SoulScript was born.

Initially, it was written in [Nim](https://nim-lang.org/), a language that I was exploring at the time.
However, it was later changed to be written in Zig.
Of course, for no reason other than riding the hype train.
Somewhere along the way it also picked up a name change into Soulith, and the goal expanded into first-class graphics support because, well, "some graphics would be pretty nice."

That pattern did not bode well for Soulith’s long-term survival.
The project was abandoned after I finished the first chapter of the [Kaleidoscope tutorial](https://llvm.org/docs/tutorial/MyFirstLanguageFrontend/), bringing the month-long saga to an end.

For the next nine months, I continued my internship throughout sophomore year and did a lot of code reviews.
Quite often, I was catching code style inconsistencies.
It felt nit-picky to point them out, but important enough to call out anyway.
I hated being seemingly the only person who cared about these inconsistencies, and eventually the thought of making a programming language crossed my mind again.

This time, I decided to take the ideas I liked from Soulith and mix them with new ones in a new language&mdash;**Soulite**.

# Motivation

First of all, I'd like to emphasize that this language is opinionated towards *my* vision of an "ideal" programming language.
Make no mistake: I do not believe Soulite is going to be that ideal language any time soon, and it certainly won't be the ideal language for everyone.
Still, I do believe that keeping the syntax sane is a step in the right direction.

### Intentional Syntax Limitations

Soulite aims to have reasonable uniform syntax whenever possible.
That ranges from forcing tabs as indentation to removing commas altogether.
For example, you might've already noticed Soulite's lack of commas:
```
add(1 2) == 3
```
In my eyes, this is a necessary evil. In too many languages, there are endless comma style variations:
|`add(1, 2)`|`add(1,2)`|`add(1 , 2)`|`add(1 ,2)`|
|-|-|-|-|

This becomes a surprisingly common headache when working with code written by different people.
By removing commas, these variations disappear.
As a nice bonus, there's also less syntactic noise.

### Compact yet Readable

As a person whose first programming language was Python, languages with the [off-side rule](https://en.wikipedia.org/wiki/Off-side_rule) have a special place in my heart.
To me, code written in those languages often look simpler and more approachable.

However, simply looking like Python isn't enough.
English keywords should be eliminated altogether to reduce visual noise further, while also enabling other benefits.
Remember those frustrating moments when you wanted to name your variables `type` or `var` in other languages but couldn't because they're reserved keywords?
Well, rest assured that this wouldn't be a problem!

It's also my hope that the lack of English keywords will make Soulite easier for non-English-speaking developers to learn, or at least make programming feel a little less English-first.