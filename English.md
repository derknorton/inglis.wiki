### Welcome
No doubt this page looks rather strange to you. But parts of it should also
seem oddly familiar. It might help if you try to speak the words out load as
you read them. Every word is from the English language but is written
phonetically. You are now part of an experiment.

### TL;DR
The following letters have been added or modified from their traditional
English pronunciations:
 * q has been removed
 * c → "ch"
 * x → "sh"
 * θ → "th"
 * ı → a dotless "i"
 * ȷ → a dotless "j"
 * ω → "o͝o" as in "put", "look" and "should"
 * á é í ó ú ώ → "ay", "ee", "eye", "oh", "oo", and "ow"

### Background
During the 9th century BCE (before the common era) a very smart Greek sat down
and modified the Phoenician alphabet—which was made up of only consonants—by
reusing the unused consonants to represent the Greek vowels. This resulted in
the first complete, phonetic-based alphabet. The Romans then adapted the
Greek alphabet into the Latin one we use for English today.

This experiment takes the process to the next level. I have modified the
traditional Latin alphabet such that each letter represents a single sound. This
should make it much easier to learn to read and write English for someone who
already knows how to speak it like school children or ESL students.

![Inglıx](https://raw.githubusercontent.com/wiki/derknorton/inglix/docs/images/Inglix.jpg)

Since each letter has a unique sound a student learning to read and write the
phonetic version of English (aka Inglıx) only needs to learn 33 letters each
with a single unique sound instead of learning the spelling of tens of thousands
of words. What took years to learn the traditional approach can instead be done
in a matter of weeks or months. No more rules like
>    *i* before *e*,
>    except after *c*,
>    or when sounded like "ay",
>    as in _neighbor_ or _weigh_.

to learn.

### Modifications
Traditional English contains redundant consonants like "c", "q" and "x", as well
as consonant sounds requiring multiple letters lík "ch", "sh" and "th". I
assigned the letter "c" to the sound "ch", and the letter "x" to the sound "sh"
similar to other languages including _Czech_, _Mandarin_ and _Portuguese_. The
letter "q" was not useful so it was dropped completely. In its place the Greek
letter "theta" (Θθ) is used to represent the traditional "th" sound.

Since a traditional vowel typically has both a "short" sound and a "long" sound,
I needed a way to distinguish between the two sounds. An acute accent mark (´)
is added to each vowel to signify a "long" sound, otherwise the sound is "short".
To avoid confusion between an accented "í" and a regular "i" the dot on the
regular "ı" was removed. The same was done for the "ȷ" for consistency. This
way there is only a single adornment for which to look and it always represents
a "long" vowel sound.

There are additional vowel sounds-heard in words like "put", "look" and
"should"—that were not associated with the traditional vowels. So a new vowel
was needed, the words containing these sounds often involve the letters "o" and
"u" but have very different sounds from those vowels. I chose the Greek letter
"omega" (Ωω) as a new vowel. Since it is a vowel in the Greek language, it too
can be adorned with the acute accent mark (´) to signify the "long" sound.

### Custom Keyboards
Since the traditional English keyboards don't display the dotless "i" and "j"
letters or the additional Greek letters it makes sense to define a custom
keyboard for your computer. I have created one for the Mac
[here](https://github.com/derknorton/inglix/tree/main/keyboards/Ingl%C4%B1x.bundle).
You can create one yourself for Windows 11
[here](https://www.microsoft.com/en-us/download/details.aspx?id=102134).

For consistency, the keyboard mappings should be as follows:

| Symbol | Mac               | Windows 11     |
|:------:|-------------------|----------------|
| aeıou  | \<vowel>          | \<vowel>       |
| áéíóú  | \<option>\<vowel> | \<alt>\<vowel> |
| "ω"    | q                 | q              |
| "ώ"    | \<option>w        | \<alt>w        |
| "Ω"    | Q                 | Q              |
| "Ώ"    | \<option>W        | \<alt>W        |
| "Θ"    | \<option>5        | \<alt>5        |
| "θ"    | \<option>%        | \<alt>%        |
