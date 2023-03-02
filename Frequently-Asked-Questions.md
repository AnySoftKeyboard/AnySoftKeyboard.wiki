The high customisability of Any Soft Keyboard (ASK) results in a complex settings structure that makes it sometimes hard to find what you're looking for. Sometimes people request features that already exist in the app, but are difficult to find! That's what this FAQ is for. While the [Quick Start as a User](https://github.com/AnySoftKeyboard/AnySoftKeyboard/wiki/Quick-Start-as-a-user) covers common topics, here you find recipes for more advanced wishes one might have. We also included some handy but lesser known features.

This site is work under construction! If you see errors or would like to see other "hacks" included in this list, please leave a comment in [Discussions](https://github.com/AnySoftKeyboard/AnySoftKeyboard/discussions) and tag `@alchemiker` so I can have a look on it.

Have fun using your open-source keyboard and discovering new features!

## Language

### How to combine one language keyboard with another language dictionary?

1. Switch to the keyboard you want to change the dictionary for.
2. Long-press on the `Enter` key (`↵`).
3. choose "Override default dictionary" from pop-up.
4. choose the language you want from the list.
5. If your desired language doesn't show up in the list, you have to install a suitable language pack from the Google Play Store or elsewhere.

### How to add a word to a dictionary?

1. Inside the ASK app, choose "🌐 Language" from the bottom row menu.
2. Go to "Configure correction behaviour and other dictionaries."
3. Go to "Words editor"
4. From the dropdown menu in the top bar, choose the language you want to add the word to.
5. Tap on the three-dots-menu in the upper right corner > "Add word"
6. Add the word and tap :checkmark: to save.
7. Restart the app.

Now if you start typing the first letters of the suggested word, it will show up in the suggestions.

### How to remove a word from the dictionary?

#### Case 1: The word is part of the default dictionary that came with the keyboard

- swipe up the word from the suggestions list to remove it
Comment: it is a # known bug that at this moment this sometimes doesn't work as expected.

#### Case 2: The word is a custom word

1. Inside the ASK app, choose "🌐 Language" from the bottom row menu.
2. Go to "Configure correction behaviour and other dictionaries."
3. Go to "Words editor"
4. From the dropdown menu in the top bar, choose the language you want to remove the word from.
5. Find the word you want to remove in the word list.
6. Tap on the waste bin icon next to the word to delete it from your dictionary.
7. Restart the app.


## Layout

### How to enable gesture-typing [BETA]?

1. Inside the ASK app, go to "Gestures" in the bottom row.
2. Set a tick at "Enable gesture-typing [Beta]"
3. Read the warning about this feature being in Beta and maybe being buggy.
4. If you still agree to try it out, tap at "got it".

### How to change the top keyboard row?

1. Inside the ASK app, go to "🎨 UI" in the bottom app bar.
2. Choose "Tweaks and more." 
3. Tap on "Common top generic row".
4. Choose from the proposed layouts the one that you like the most. With arrows, numbers, special keys or completely without top row!

At the moment it is not possible to create a completely customized top row.

#### How to make a top keyboard row show up only upon a gesture?

1. Inside the ASK app, go to "🎨 UI" in the bottom app bar.
2. Choose "Tweaks and more." 
3. Choose "Tweaks".
4. Set a tick :tick: at "Use Top-Extension keyboard". Now if you swipe up from any key in your top row, the extension keyboard will show up, as long as you don't release your finger from your touchscreen.
5. If the Top-Extension keyboard disappears too fast for your liking, set a tick at "Make Top-Exteinsion keyboard sticky", too. Then it will disappear only after you tap somewhere outside of it.

### How to change the bottom keyboard row?

1. Inside the ASK app, go to "🎨 UI" in the bottom app bar.
2. Choose "Tweaks and more." 
3. Tap on "Common bottom generic row".
4. Choose the one you like.

### How to change the height of the buttons?

1. Inside the ASK app, go to "🎨 UI" in the bottom app bar.
2. Choose "Pick and configure keyboard themes."
3. Tap on the gear symbol ⚙ in the upper right corner of the app screen.
4. To edit the height of the keyboard when the device is vertically oriented, choose "Keys height factor in portrait mode".
   To edit the height of the keyboard when the device is horizontally oriented, choose "Keys height factor in landcape mode".
5. Small adjustments have great effect! To decrease the button size, choose a value a little bit below 1. To increase the button size, choose a value a little bit above 1. Values can range from 0.5 to 2.0.

### Is there a quick menu inside the app?

Yes! Actually there are two:

#### The utility keyboard

1. You should be able to see it if you swipe up from your space bar.
2. If that doesn't work, open the ASK app, and go to "Gestures" in the bottom menu bar.
3. Find the setting "Swipe spacebar up"
4. Choose the option "Show utility keyboard" from the pop-up. (It's the second-last option in the list)

#### Special settings menu

1. This one shows up on long-press on the `Enter` key (`↵`) and is rather seldom needed.

### The bottom row of my keyboard looks broken. What can I do?

This is a known issue with some kinds of devices. Try the following fix:
1. Inside the ASK app, go to "🎨 UI" in the bottom app bar.
2. Choose "Keyboard effects and experience".
3. Set the tick at "Draw behind the navigation bar".

## Suggestions & Auto-correction

### How to turn off both suggestions and auto-correction?

1. Inside the ASK app, go to "🌐 Language"
2. Choose "Configure correction behaviour and other dictionaries".
3. Turn the toggle at "Show suggestions" off.

### How to turn off all auto-correction but leave suggestions on?

1. Inside the ASK app, go to "🌐 Language"
2. Choose "Configure correction behaviour and other dictionaries".
3. Turn the toggle at "Show suggestions" on.
4. Turn "Quick fixes and abbreviations" off.
5. Tap on "Auto-select suggestion aggressiveness".
6. In the appearing pop-up, select the option "off".

### I don't like how the auto-correct feature treats spaces. What are my options?

#### Swap punctuation and space

1. Inside the ASK app, go to "🌐 Language"
2. Tap on "Tweaks and more."
3. Tap on "Swap punctuation and space" to turn this feature either on or off.
Btw. you find there on this setting screen some other special settings which you might find interesting in that context.

### Space after candidate pick

1. Inside the ASK app, go to "🌐 Language"
2. Tap on "Tweaks and more."
3. Tap on "Space after candidate pick" to turn this feature either on or off.

## Miscellaneous

### How to switch quickly between ASK and other keyboards?

1. Look if you have a little keyboard symbol from your Smartboard UI in the lower right corner of your Smartphone screen. Tap it to open a switcher.
2. If you don't have that symbol (some phones haven't it), swipe up from the `Enter` key (`↵`), and choose "Change input method" from the appearing menu. 

### Is there a shortcode for emojis?

Yes! If you have suggestions activated, you can activate shortcodes, so that if you type `:laugh`, this emoji will be suggested: 😂

1. Inside the ASK app, go to "☻ Setup Emojis".
2. Tap on the gear ⚙ symbol in the upper right corner of the app screen. 
3. Put a tick mark at the option "Suggest Emojis by tag typing".

Tip: to find out the shortcodes of emojis, you can long-press on them in the emoji menu to see the different abbreviations.
Tip2: upon typing `:`, ASK shows you a list of your recently used emojis in the suggestions.

### How to change the default domain for URLs?

1. Inside the ASK app, go to "🎨 UI" in the bottom app bar.
2. Choose "Tweaks and more." 
3. Choose "Tweaks".
4. Tap on "Domain text".
5. Set your preferred domain suffix, e.g. `.de`

### Can I change the behaviour of the Power-Saving mode?

Yes, you can!
1. Inside the ASK app, go to "🎨 UI" in the bottom app bar.
2. Choose "Keyboard effects and experience".
3. Go to "Power-Saving settings".
4. Here you can selectively enable or disable different features of the Power-Saving mode, e.g. dark theme, key-press vibrations etc., or also disable the Power-Saving mode altogether.

### How to hide the keyboard name?

If you don't want for the keyboard name to show up on the space bar, do the following:
1. Inside the ASK app, go to "🎨 UI" in the bottom app bar.
2. Choose "Pick and configure keyboard themes."
3. Tap on the gear symbol ⚙ in the upper right corner of the app screen.
4. Un-tick the option "Show keyboard name".


***
To do:
- add pictures
- add index
