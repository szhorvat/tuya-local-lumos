# Background

This document is for looking things up. None of it is needed to install or test the device description, which is covered in the [README](README.md).

| Question | Short answer |
| --- | --- |
| [Why is there a Sunrise effect button, and why do the alarms have reset buttons?](#why-there-is-a-sunrise-effect-button-and-alarm-reset-buttons) | The lamp does not report some settings after a restart. The buttons set them to known values. |
| [Does a different product ID matter?](#why-a-different-product-id-is-not-a-problem) | No. |
| [Why are there optional packages?](#why-there-are-optional-packages) | Some conveniences need logic that a device description cannot contain. |
| [Why do the lights depend on DP 134?](#why-the-lights-depend-on-dp-134) | The on/off values of the lamp are often outdated. |
| [Where do the names come from?](#where-the-names-come-from) | From the Smart Life app. |
| [How does the lamp behave around alarms?](#how-the-lamp-behaves-around-alarms) | It ignores light commands while ringing, and does not report all changes. |
| [How does the colour correction work?](#how-the-colour-correction-works) | With a gamma and a white balance setting, which can be adjusted. |
| [Why does the radio switch depend on the current track?](#why-the-radio-switch-depends-on-the-current-track) | The lamp does not report when a sound replaces the radio. |

All statements about the lamp are based on tests with one model (product ID `zekgzhphux3md5mp`). Others may behave differently. Lamp functions are identified by their data point (DP) number, as in the device description.

## Why there is a Sunrise effect button and alarm reset buttons

These buttons exist for the same reason: the lamp does not report all of its settings when asked.

The lamp packs related settings into a single value. DP 103 holds the current light effect along with its colours and speed. DP 109 and DP 111 each hold all the settings of one alarm. To change one setting, the whole value must be sent back, so the rest of it must be known.

The lamp sends these values only when they change. They are missing from its status reply, so after Home Assistant restarts or the lamp's entry is reloaded, Tuya Local has no way to know them. Until the lamp sends them again, changing an effect or an alarm setting fails with the message "Cannot mask unknown current value". This is the safe outcome, as guessing the missing part could overwrite settings with wrong ones.

The buttons avoid the problem by sending a complete, known value:

- **Sunrise effect** turns on the Sunrise effect. It also resets the effect colours and speed stored in DP 103. All effects can be chosen afterwards. Choosing an effect in the app works too. So does turning the lamp on with the knob at the top, on the tested lamp. Versions with touch controls may behave differently.
- **Alarm 1 reset** and **Alarm 2 reset** replace all settings of that alarm: 12:00, once, with the Sunrise light. The alarm can be edited from Home Assistant afterwards. To keep the existing settings, change something about the alarm in the app instead, which makes the lamp send the whole value.

Other devices have the same limitation, and it has been discussed in Tuya Local before:

- [Issue 5169](https://github.com/make-all/tuya-local/issues/5169) describes the same situation with a different device. The conclusion there was that it is caused by the device not providing the data, and that it has no good general solution.
- [Pull request 4986](https://github.com/make-all/tuya-local/pull/4986) explains why unknown values are not simply assumed to be zero: for some devices, a wrong assumption could cause serious problems.
- [Issue 6107](https://github.com/make-all/tuya-local/issues/6107) was solved for another device by adding an entity that sets the complete value. The buttons here follow the same idea.

Tuya Local can also ask a device for specific values, using the `force` option. This should not be used with this lamp. When it was tried with DP 103, the lamp did not answer, and then dropped off the network until it was unplugged.

## Why a different product ID is not a problem

The product ID only helps Tuya Local recognise a lamp when it is added. An entry that already exists is not affected. Lamps with other IDs are still recognised by their data points, so there is no need to change or remove the ID in the file. Other IDs can be added to it later.

## Why there are optional packages

A Tuya Local device description connects the functions of a device to Home Assistant entities. This works well for most of the lamp. A few things need additional logic, which Home Assistant templates and scripts can provide.

The **light package** provides one light instead of three:

- The lamp has three light modes: colour, ambient effects and night light. Each has its own switch and brightness, so each is a separate light in Tuya Local.
- It corrects colours, as described below.
- It turns the lamp on in the mode that was last used.
- It presses the Sunrise effect button by itself when this is needed after a restart.

The **radio package** provides a media player. Tuya Local has its own media player entity, but it does not fit this radio well:

- It can offer only a fixed list of sources, defined in the device description. The stations of this radio are different for everyone, and are known only after a scan.
- Its next and previous buttons need matching functions in the device. The lamp has none, so the package works out the next station from the station list.
- The lamp reports the station list only at the end of a scan. The package keeps a copy that is still there after a restart.

The device description does not depend on the packages. The "Ambient effect" and "Radio station list" sensors are there mainly to make packages like these possible.

## Why the lights depend on DP 134

The lamp has a separate on/off value for each light mode (DP 2, 102 and 104), but it does not always update them when the mode changes. More than one can be reported as on, even when the lamp is off. DP 134 reports the mode that is really active, so each light is shown as on only when DP 134 agrees.

DP 134 should not be written to. The lamp accepts the new value and reports it back, but the light does not change.

## Where the names come from

The names of the ambient effects and the built-in sounds are those shown in the Smart Life app, in English. This is the app used with the lamp that the changes were tested on, so these are the names that could be checked against what the lamp does. Other apps may use different names.

The wake light modes are the same effects, so they were renamed to match:

| Original name | New name |
| --- | --- |
| Rainbow | Rainbow |
| Candle flicker | Dawn |
| Romantic breath | Breathe |
| Quiet deep sea | Oceanic |
| Flowing colors | Aurora |
| Magic jungle | Jungle |
| Perfect party | Melody |
| Sunrise at sea | Sunrise |
| Dynamic music | Rhythm |

The original names correspond to the Chinese names in the data model of the lamp. They were also translated to other languages in Tuya Local, which the new names are not. The choice of names is not final, and can be revisited before the changes are submitted.

There are two more things to know about the sounds:

- Pink Noise and Brown Noise are swapped compared to the app. Judging by how they sound, the app has them the wrong way round.
- The alarm sounds keep their original names, such as "birds" and "sea". They may differ from the names in the new "Sound" select.

## How the lamp behaves around alarms

These are properties of the lamp and cannot be changed in the device description.

| Situation | Behaviour of the lamp | Effect in Home Assistant |
| --- | --- | --- |
| Wake light is running | The light is not reported as on. | The light is shown as off, but can be controlled after turning it on. |
| Alarm is ringing | All light commands are ignored. | Controls return to their previous state. Stop or snooze the alarm first. |
| Alarm is snoozed | Light commands work. | If snooze is set to affect both sound and light, the wake light starts again when the alarm rings again. |
| Alarm is stopped | The light turns off, but this is not reported. | If the light was shown as on, it stays that way. Turn it off in Home Assistant to correct this. |

If an alarm is set to a time that is closer than its wake light duration, the wake light starts within about a minute.

The "Alarm 1 state" and "Alarm 2 state" sensors can be used in automations that depend on this.

## How the colour correction works

This applies only to the light package. Without correction, colours look pale and white looks bluish. There are two adjustments, which can be changed with sliders in Home Assistant:

- **Gamma** makes colours more saturated. 1.0 means no correction.
- **White balance** sets the strength of red, green and blue. 255 means unchanged.

The initial values were found by eye on one lamp, so another lamp may need different ones. To adjust them:

1. Set gamma to 1.0 and all three white balance values to 255.
2. Choose colours on the combined light until it looks neutral white. Comparing it with another white lamp helps.
3. Enter the red, green and blue values of that colour as the white balance.
4. Increase gamma until pale colours look right.

The sliders return to their initial values when Home Assistant restarts. To keep new values, change the `initial` lines in `lumos_light.yaml`. After that, the sliders are not needed in everyday use and can be hidden in Home Assistant.

## Why the radio switch depends on the current track

When a built-in sound is started while the radio plays, the lamp switches to the sound but keeps reporting the radio as on (DP 130), even after the sound is stopped. The lamp also reports the current track (DP 127), and the radio is one of the tracks. The radio is therefore shown as on only when it is the current track.

This has one drawback. If the radio is off when a station scan is started, it plays after the scan, but the lamp does not report the new track. The radio is then shown as off. Turning the radio on before scanning should avoid this. As scans are rare, this was preferred over a more complicated solution.
