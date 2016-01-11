Bouncing this stuff back and forth a bit with some other linguists...

Doing IPA on Mobile is going to be a bit of a tough nut to crack. MOST people, linguists or not, would be using thumbs more than anything to type on a mobile device. That is not optimal for longer transcriptions.

Maybe Corpus/Glossa will do some gnarly stuff with remapping the Software keyboards. Remapping soft keyboard input is an interesting UI problem to solve -- and there aren't many developers who have even attempted this yet (as evidenced by the lack of tools available). Lots of thinking on this, and I think I have come to some conclusions.

* IPA Chart access via a keyboard extension bar.
  	* All the diacritics will need to be browsable, as regardless your keylayout, some of these won't be obvious or easy to find at all.
  	* some of the consonants might also be kinda tough to find, browsable charts here a MUST
  	* See [Mattt](http://mattt.me/2010/designing-an-ipa-keyboard-for-the-ipad/)'s Vowel entry idea... but I think that optimally, a 'tap-hold' electronic vowel synthesis/check could be integrated as well.
* Predictive consonant suggestions
  	* Basically, when you type a consonant, there's a palette with suggested/similar consonants (that consonant's "family"). If you press one of those, it replaces the-character-you-typed* (maybe more on that later!) with the one you selected.
  	* Maybe, as you make enough of these substitutions, Glossa will intelligently change the key layout, as it notices you aren't using certain keys/characters.
  	* UI for this could maybe use colors... as you use a character more and more often, the color of the suggested character could get redder and redder, until POP! It finds it's way into your keyboard, with some green or blue color, so that you notice it changed.
  	* And 'edit mode' for your own keyboard manipulation should also be seriously considered... tap-hod your keyboard's KEYS, then they wiggle, and tapping them gives you a context menu allowing you to make changes to individual keys (i.e. undo a change Glossa automatically made, or work up your own personalized IPA keylayout, specific to you and the language you are transcribing.
* Our app might need to recognize official 'shorthands' for IPA... (Kirshenbaum, SAMPA, x-SAMPA)