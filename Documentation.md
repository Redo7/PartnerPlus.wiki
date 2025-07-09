>[!IMPORTANT]
>It's recommended to install the widget using the [widget.io](https://chromewebstore.google.com/detail/widgetio/fcgbjpajcfjnjgfdeookpnoefgcliljj) extension. For detailed installation process, read [Easy](https://gist.github.com/Redo7/5e5d9525adad476f6ab0f3f4262f112e) or [Manual](https://gist.github.com/Redo7/dc4b003710fc05655b14dd5ca257df32) setup.

# Quickstart guide

1. Install the widget using either the manual or easy method.

2. Change the current amount to the `Partner Plus progress` amount visible somewhere in your dashboard on twitch.

# Chat Commands

>[!TIP]
>The goal supports `Chat Commands`!
>
>To make it easier for you to adjust some things on the fly you can just type these chat commands in your chat and have the goal reflect these changes.

!goal `set` `number` - Sets the total goal amount to the `number` you put in

!goal `current` `number` - Sets the current goal amount to the `number` you put in

!goal `append` `number` - Adds the `number` of subs to the current goal

!goal `type` `sub` / `donation` / `cheer` - Changes goal type

!goal `title` `some title here` - Changes goal title

!goal `reset` - sets the goal to `0`

!goal `notice` - displays the Partner Plus info box

# Setup

`Goal layout type` - Switch between 1 of 4 goal layouts

`Bar orientation` - Change between `Vertical` and `Horizontal` orientations for the `Bar Regular` and `Bar Compact` settings

`Currency display type` - `Donation goal only` How should the currency be displayed?

- Symbol - Ex. `$`, `€`, `£`

- Code - Ex. `USD`, `EUR`, `GBP`

`Currency position` - Symbol used in donation alerts

- Left of amount - Ex. `$60` or `USD60`

- Right of amount - Ex. `60$` or `60USD`

`Mods can use commands` - Toggling this on will allow moderators to control the goal via chat commands (listed above)

`Widget scale` - The scale factor of the widget. Used for resizing.

# Goal

`Goal type` - Which event should the goal react to? `Subscription` / `Donation` / `Cheers`

`Current amount` - Use this to set the amount the goal is currently at. Ex. `40`/100. Needs to be confirmed with the `Update current amount` button below.

`Goal amount` - Use this to set the goal amount you're trying to achieve. Ex. 40/`100`. Needs to be confirmed with the `Update goal amount` button below.

# Plus Program

`Plus Program Mode` - Disables `Gifted` and `Prime` subs from counting towards the goal. Will count only subs and resubs, and add points depending on the tier of the subscription.

Turning this on or off will cycle between two title options, `Custom` and `Default` (the one that says "Partner Plus" and displays the level). You can set your custom title in the `Fonts & Title` group.

`Program` - Changes the default title to say either `Affiliate` or `Partner`

`LATAM Mode` - Uses lower values to reflect the changes twitch made to the plus program for streamers in the LATAM area.

`Plus Program Level` - Sets the required Plus Points amount for the set level as the goal.
- `100` for Lv. 1
- `300` for Lv. 2

with `LATAM Mode` enabled:
- `50` for Lv. 1
- `200` for Lv. 2

`Display notice every # seconds` - How often should the Partner Plus info box show up? `#` should be an integer representing the amount of seconds it takes between the start of one cycle and the other. The animation lasts for around 8 seconds, it is not recommended to set it lower than that.

#### Set this to `0` in order to fully disable the periodical display of the notice.

# Goal Reset

`Reset goal every` - `Day` / `Week` / `Month` / `Year` / `Decade` / `Century`

`Reset Hour` - What hour should the goal be reset at?

`Reset Hour AM/PM` - Is the hour above `AM` or `PM`?

#### `Reset hour` and `Reset hour AM/PM` are always considered in each of the `Reset goal every` settings.

`Reset Week day` - The day the goal resets at for the `Week` setting

`Reset Day` - The day the goal resets at for the `Month` setting

#### The `Year`, `Decade`, and `Century` options will reset on Jan 1st for each of them, just in a different interval.

`Year` resets every year, `Decade` every year divisible by 10, and `Century` every year divisible by 100. `Century` can also be used as a `Do not reset` setting :^)

# Fonts & Title

`Font name` - Name of the font used for general text on the widget. Has to be available on [Google Fonts](https://fonts.google.com)

`Counter font name` - Name of the font used on the counters. Has to be available on [Google Fonts](https://fonts.google.com)

`Goal font size` - Fonts size of the bar counter

`Title font size` - Font size for the custom title on top of the widget

`Goal title` - The title you want the goal to have. Needs to be confirmed with the `Update title` button below.

# Theme

`Theme` - Which color options should the goal use?

- Default - The original, default theme

- Custom - The color options from the fields below

# Animations

`Animation In` - Animation for the appearing text

`Animation Out` - Animation for the disappearing text

>[!CAUTION]
>It is best to use the same animation set for both `Animation In` and `Animation Out`. Otherwise the animation may not play.
>
>Ex. `Fade In - Up` and `Fade Out - Up`. 

`Animation duration` - The duration for the animation to take place in ms (milliseconds)