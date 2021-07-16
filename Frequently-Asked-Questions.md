### Table of Contents
- [I got this error :](#i-got-this-error-)
- [I see a list of changelogs but I don't know what to do](#i-see-a-list-of-changelogs-but-i-dont-know-what-to-do)
- [How can I edit my appearance ? / When I edit my `Identity Code` my appearance doesn't change in-game](#how-can-i-edit-my-appearance---when-i-edit-my-identity-code-my-appearance-doesnt-change-in-game)
- [I've edited my `Head Morph` but now my camera is stuck under the map](#ive-edited-my-head-morph-but-now-my-camera-is-stuck-under-the-map)
- [How can I change my class in `ME1` ?](#how-can-i-change-my-class-in-me1-)
- [When I add some `Paragon / Renegade` points in ME1, my `Charm / Intimidate` skill is not increased](#when-i-add-some-paragon--renegade-points-in-me1-my-charm--intimidate-skill-is-not-increased)
- [When I add a power from another class in `ME2/3` for myself or my squadmate, it does not work](#when-i-add-a-power-from-another-class-in-me23-for-myself-or-my-squadmate-it-does-not-work)
- [My powers keep resetting in `ME3`](#my-powers-keep-resetting-in-me3)
- [How can I change my `Total Military Strength` in `ME3` ?](#how-can-i-change-my-total-military-strength-in-me3-)
- [What should I do to have a same gender romance ?](#what-should-i-do-to-have-a-same-gender-romance-)
- [My PS4 save has no `.ps4sav` file / When I try to open a PS4 save I got `Unsupported file` error](#my-ps4-save-has-no-ps4sav-file--when-i-try-to-open-a-ps4-save-i-got-unsupported-file-error)

## I got this error :
```
Failed to parse databases/me1_plot_db.ron
The system cannot find the path specified. (os error 3)
```
You did not properly extracted the zip archive and the `databases` folder is missing. The `databases` folder have to be in the same directory of the executable.

## I see a list of changelogs but I don't know what to do
There is a red `Open` button on the top left of the window, you can't miss it.

## How can I edit my appearance ? / When I edit my `Identity Code` my appearance doesn't change in-game
This is because the game use this text only to show your `Identity Code` in game menus and when you import your save.

If you want to change your appearance, you have to:
1. Create a new character
2. Export his/her `Head Morph`
3. Import this very `Head Morph` into your save

## I've edited my `Head Morph` but now my camera is stuck under the map
If you mess up with your head morph, the game can't load it properly and your camera is stuck under the map.
This happens most often when you enter a texture that does not exist in the game. 

## How can I change my class in `ME1` ?
Short answer: you can't.

Long answer: technically speaking, in `ME1` there is a combination of different data that define your class based on the `class` you chose when you created your character. For now, the best you can do is manually edit your talents in `Raw > Player > Talents`.

## When I add some `Paragon / Renegade` points in ME1, my `Charm / Intimidate` skill is not increased
Because you don't add `Paragon / Renegade` points legitimately, you have to increase manually your `Charm / Intimidate` current rank and max rank in `Raw > Player > Complex Talents`. (`Charm` is id `108`, `Intimidate` is id `109`)

## When I add a power from another class in `ME2/3` for myself or my squadmate, it does not work
You can't add a power from an other class without modding your game. The game will remove it instantly. You can only add a power with the `bonus power` property.

## My powers keep resetting in `ME3`
If you have more talent points than you should for your level, the game will reset your powers and recalculate your talent points. If you want to change that you have to edit your `coalesced` and this is beyond the scope of `TSE`.

## How can I change my `Total Military Strength` in `ME3` ?
You do not have a `Total Military Strength` in your save because the game simply calculate the sum of all your `War Assets`. If you want to edit your `Total Military Strength` you can chose a random `War Asset` in `Raw > Player > War Assets` and change its value to whatever you want. (The `Normandy` is id `187`)

## What should I do to have a same gender romance ?
`ME1` (Not tested):
1. Set `Romance progress` to `5`
2. Tick `Romancing Character`

`ME2`:
1. Just set `Romance progress` to `5`

`ME3`:
1. I'm not really sure, I need some user feedback.

## My PS4 save has no `.ps4sav` file / When I try to open a PS4 save I got `Unsupported file` error
You have to decrypt your save with 3rd party tools first and this is beyond the scope of TSE.
