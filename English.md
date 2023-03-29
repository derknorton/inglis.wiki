### Welcome
No doubt this paragraph looks rather strange to you. But parts of it should also
seem oddly familiar. It might help if you try to speak the words out loud as
you read them. Every word is from the English language but is written
phonetically. You are now part of an experiment.

Click [here](Home) to translate.

### TL;DR
The following letters have been added or modified from their traditional
English pronunciations:
 * c → "ch"
 * x → "sh"
 * θ → "th"
 * a e ı o u ω → "ak", "eh", "ih", "aw", "uh", "o͝o" (as ın "put" and "look")
 * á é í ó ú ώ → "ay", "ee", "eye", "oh", "oo", and "ow"
 * ı → a dotless "i"
 * ȷ → a dotless "j"
 * q has been removed

### Background
During the 9th century BCE (before the common era) a very smart Greek sat down
and modified the Phoenician alphabet—which was made up of only consonants—by
repurposing the unused consonants to represent the Greek vowels. This resulted
in the first complete, phonetic-based alphabet. The Romans then adapted the
Greek alphabet into the Latin one we use for English today.

This experiment takes the process to the next level. We have modified the
traditional Latin alphabet such that each letter represents a single
sound—usually its normal sound. This should make it much easier to learn to
read and write English for someone who already knows how to speak it—like
young school children or ESL students.

![Inglıx](https://raw.githubusercontent.com/wiki/derknorton/inglix/docs/images/Inglix.jpg)

Since each letter has a unique sound a student learning to read and write the
phonetic version of English (aka Inglıx) only needs to learn 33 letters each
with a single unique sound instead of learning the spelling of hundreds of
thousands of words. What takes years to learn in school using the traditional
approach can instead be done in a matter of days or weeks. No more memorizing
rules like:
> *i* before *e*,
>
> Except after *c*,
>
> Or when sounded as "ay",
>
> As in _neighbor_ or _weigh_.

### Modifications
Traditional English contains redundant consonants like "c", "q" and "x", as well
as consonant sounds requiring multiple letters lík "ch", "sh" and "th". We
repurposed the letter "c" to represent the sound "ch", and the letter "x" to
represent the sound "sh"—similar to other languages including _Czech_, _Mandarin_
and _Portuguese_. The letter "q" was not useful so it was dropped completely. In
its place the Greek letter "theta" (Θθ) is used to represent the traditional "th"
sound as in modern Greek.

Since a traditional vowel typically has both a "short" sound and a "long" sound,
We needed a way to distinguish between the two sounds. Historically—in Latin—a
precursor to the [acute accent mark](https://en.wikipedia.org/wiki/Acute_accent#History)
(´) was added to each vowel to signify a "long" vowel sound, otherwise the sound
was assumed to be the "short" vowel sound. We have adopted this approach with all
the vowels in Inglıx. To avoid confusion between an accented "í" and a regular
"i" the dot on the regular "ı" has been removed. The same has been done for the
"ȷ" for consistency. With this approach, there is only a single adornment for
which to look and it always represents a "long" vowel sound.

There are additional vowel sounds—heard in words like "put", "look" and
"should"—that were not associated with the traditional vowels. So a new vowel
was needed, the words containing these sounds often involve the letters "o" and
"u" but have very different sounds from those vowels. We chose the Greek letter
"omega" (Ωω) for the new vowel. Since omega is a vowel in the Greek language,
it too can be adorned with the acute accent mark (Ώώ) to signify the "long"
vowel sound which sounds like "ow".

### Challenges
There is probably no perfect mapping between the sounds we produce and any
alphabet we use to attempt to capture them. Inglıx is no different.  The
combination of a vowel followed by the letter "r" can be tricky.

We have attempted to standardize the relevant vowel combinations as follows:
 * "ár" as in "air", "their" and "care"
 * "ér" as in "ear", "year" and "here"
 * "ír" as in "ire", "choir", and "fire"
 * "or" as in "are", "far" and "car"
 * "ór" as in "oar", "for" and "core"
 * "ur" as in "enter", "sir" and "purr"
 * "úr" as in "tour" "sure" and "pure"
 * "ώr" as in "our", "flour" and "tower"

The case that causes the most confusion is the "or" case. It seems like it
should instead be "ar" since each of the examples has an "ar" in it. But the
"short a" sounds like "ak" as in "hat", and the "short o" sounds like "aw" as
in "hot", so words like "car" ("caw" + "r") have a "short o" rather than a
"short a". Remember that it is only people who already know how to read and
write English that see a problem with this. It makes perfect sense to people
who are learning it for the first time.

Another vowel sound that causes some confusion is the "oy" sound in words like
"boy" and "join". In Inglıx it is really two vowel sounds put together: "óé".

### Custom Keyboards
Since the traditional English keyboards don't display the dotless "ı" and "ȷ"
letters or the additional Greek letters it makes sense to define a custom
keyboard for your computer. We have created one for the MacOS
[here](https://github.com/derknorton/inglix/tree/main/keyboards/Ingl%C4%B1x.bundle).
You can create one yourself for Windows 11
[here](https://www.microsoft.com/en-us/download/details.aspx?id=102134).

For consistency, the keyboard mappings should be as follows:

| Symbol | MacOS             | Windows 11     |
|:------:|-------------------|----------------|
| aeıou  | \<vowel>          | \<vowel>       |
| AEIOU  | \<Vowel>          | \<Vowel>       |
| áéíóú  | \<option>\<vowel> | \<alt>\<vowel> |
| ÁÉÍÓÚ  | \<option>\<Vowel> | \<alt>\<Vowel> |
| "ω"    | \<option>q        | \<alt>q        |
| "ώ"    | \<option>w        | \<alt>w        |
| "Ω"    | \<option>Q        | \<alt>Q        |
| "Ώ"    | \<option>W        | \<alt>W        |
| "Θ"    | \<option>5        | \<alt>5        |
| "θ"    | \<option>%        | \<alt>%        |

### Automatic Translation
If an experiment like this one has any chance of succeeding, we need to be able
to automatically translate English to Inglıx and vice versa. This is possible
with a couple caveats. English words like "there", "their" and "they're" all get
translated to "θer" so that when translating from Inglıx to English there are
ambiguities that must be resolved. An automated translator would need to insert
something like "[their, there, they're]" so that a human (or automated semantic
checker) could choose the right one base on the context.

It turns out that there are possible ambiguities in both directions. For
example, when translating from English to Inglıx there are words like "read"
that may be pronounced as "réd" or "red" depending on context. So again, an
automated translator would need to insert both options as "[réd, red]" in the
translation.

That said, We am currently developing automatic translators for both directions
[here](https://github.com/derknorton/inglix).

### Participation
If you made it this far and still find this experiment interesting please feel
free to email [us](mailto:derk.norton@gmail.com).
