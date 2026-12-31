# Dekala Lumos sunrise alarm clock for Tuya Local

This is an improved [Tuya Local](https://github.com/make-all/tuya-local) device description for the Dekala Lumos sunrise alarm clock. It adds the light effects, one of the main features of the lamp, and fixes problems with the lights, the brightness and the radio. The state of the alarms and the built-in sounds are now available too.

It was developed with substantial AI assistance, and tested extensively by hand and in daily use over several weeks, on one version of the lamp. The next step is to find out if it works on others, so that it can be submitted to Tuya Local in good shape.

**Where to start:**

- **To test it on your lamp**, read [Trying it out](#trying-it-out).
- **If you already use the original file**, look through [What changed](#what-changed) first. One change can affect automations.
- **If something seems wrong**, check the [known problems](#known-problems).
- **To find out why something works the way it does**, look it up in [BACKGROUND.md](BACKGROUND.md).

## What is included

The **device description** gives access to the functions of the lamp as separate controls. Two optional **Home Assistant packages** combine these into something more convenient for everyday use. The light package is especially recommended, as it makes a big difference.

| | Device description alone | With the package |
| --- | --- | --- |
| **Light** | Three separate lights. Effects and brightness work well, but most colours look pale and white looks bluish. | One light with all modes. Colours look as they should, which makes the colour mode usable. |
| **Radio** | On/off, frequency and station scan. The list of stations is not readable. | A media player with the stations to choose from. |
| **Alarms, sounds, display** | Complete | No package needed |

## Trying it out

### 1. The device description

In `custom_components/tuya_local/devices/`, replace `dekala_lumos_alarm_clock.yaml` with [this version](dekala_lumos_alarm_clock.yaml), and keep a copy of the original somewhere else. Then reload the lamp's entry in Tuya Local. The product ID in the file may not be that of your lamp, but [this does not matter](BACKGROUND.md#why-a-different-product-id-is-not-a-problem).

Press the new "Sunrise effect" button. This turns the light on and makes the other effects available. (It is needed once after each restart or reload, because the lamp does not report its current effect by itself. [More about this](BACKGROUND.md#why-there-is-a-sunrise-effect-button-and-alarm-reset-buttons). The light package does it automatically.) Then try the following:

- **Effects:** the ambient light now has the nine effects of the lamp, such as Sunrise, Oceanic and Aurora. They are well worth trying. Their names should match those in the app.
- **Lights:** when switching between the color, ambient and night lights, only the active one is shown as on.
- **Brightness:** it changes directly, and no longer fades up from dark each time.
- **Alarm state:** each alarm has a new sensor that shows if it is ringing, snoozed or idle. To see it change, set an alarm a few minutes ahead in the app, snooze it when it rings, and then stop it. The other alarm controls work as before.
- **Sounds and volume:** the names of the sounds match those in the app, and the volume has 10 steps. When nothing is playing, the volume is shown as unknown, and no longer as 5%.

### 2. The packages

Copy [`lumos_light.yaml`](packages/lumos_light.yaml) and [`lumos_radio.yaml`](packages/lumos_radio.yaml), or just one of them, to the [packages](https://www.home-assistant.io/docs/configuration/packages/) folder of Home Assistant. Before using them, adjust the entity IDs in the SETTINGS block at the top of each file to those of your lamp, as they depend on how it is named in Home Assistant. Nothing else in the files needs editing. Then restart Home Assistant.

**Light:** use the new "Lumos" light in place of the three separate ones. All modes and effects are in its effect list. Colours are much more accurate than with the device description alone: they no longer look pale, and white is more accurate too. The correction was set up by eye on one lamp, and [can be adjusted](BACKGROUND.md#how-the-colour-correction-works) if colours look wrong on yours.

**Radio:** turn the radio on, then turn on "Scan stations" and wait for about a minute until it turns itself off. The radio keeps playing after the scan until it is turned off. Now switch between the stations in the "Lumos radio" media player. If it shows the wrong state, see the [known problems](#known-problems).

### Going back

Restore the original file and reload. Updating Tuya Local also restores the original, so the new version must be copied again after an update.

## What would help

The goal is to find out if one device description can serve different versions of the lamp. If it works well on yours, it can be submitted as an update to the existing one. If it needs small adaptations, they can be made first. If the lamps turn out to be too different, two separate descriptions may be the better choice.

Any feedback is appreciated, even if it is only "it works". The most useful details would be the product ID of the lamp, and anything that behaves differently from the description above. If a light shows the wrong state, it helps to know the value of the "Active lights" sensor at that time. If names differ, it helps to know which app is used.

The product ID is in the device details on the Tuya developer platform, or in Tuya Local's debug log as `productKey`. The log also contains private information, so it is best not to post all of it.

## What changed

In the opinion of @szhorvat, who uses the lamp every day, these changes are a huge improvement in usability. In many ways, Home Assistant is now more convenient than the Smart Life app.

**New**

- **Light effects:** all nine effects of the lamp can be chosen on the ambient light. Before, this was possible only in the app or on the lamp. The "Sunrise effect" button makes them available after a restart.
- **Alarm state:** a sensor for each alarm shows if it is ringing, snoozed or idle.
- **Radio stations:** the lamp can scan for stations.
- **Sounds:** the built-in sounds can be played.

**Fixed**

- **Brightness:** every change made the light go dark and fade up again, and it never got as bright as with the app. Now it goes straight to the new brightness. (Colour changes still fade up from dark. The lamp does this with the app as well.)
- **Lights that seemed to be on:** after the lamp switched to another mode, the previous light was often still shown as on, and turning it off did nothing. Now only the active light is shown as on.
- **Radio tuning:** only whole MHz could be chosen, so most stations could not be tuned in properly. Now it works in steps of 0.1 MHz.
- **Radio state:** the radio was still shown as on after a built-in sound had replaced it. Now it is shown as off.
- **Volume:** the slider had many positions that made no difference. Now it has the same 10 steps as the lamp. When nothing was playing, the volume was shown as 5%. Now it is shown as unknown.
- **Alarm reset buttons:** they set the alarm to midnight, every day. Now they set it to 12:00, once. They still replace all settings of the alarm.

**Renamed**

- The options of the "wake light mode" selects now have the names used in the Smart Life app. **Automations that set them need updating.** See the [old and new names](BACKGROUND.md#where-the-names-come-from).

All entities of the original file are still there, with the same IDs. This, and the names of the new entities, may still change before the submission.

## Known problems

- After a restart or reload, effects and alarm settings cannot be changed until the lamp has reported them. Press "Sunrise effect", or change the alarm in the app. The light package takes care of the effects by itself. ([Why?](BACKGROUND.md#why-there-is-a-sunrise-effect-button-and-alarm-reset-buttons))
- While an alarm rings, the lamp ignores all light commands. When the alarm is stopped, the light turns off, but may still be shown as on. ([More on alarms](BACKGROUND.md#how-the-lamp-behaves-around-alarms))
- If a station scan is started with the radio off, the radio is shown as off afterwards, although it plays. Turning it on before scanning should avoid this. ([Why?](BACKGROUND.md#why-the-radio-switch-depends-on-the-current-track))

## How this was made

The starting point was the [original description](https://github.com/make-all/tuya-local/blob/2026.12.2/custom_components/tuya_local/devices/dekala_lumos_alarm_clock.yaml) in Tuya Local 2026.12.2, which is the first commit here. The changes were developed with Claude Opus 5.5 and 5.6, and then broken down, using AI assistance, into a logical series of commits. Each can be reviewed on its own, and explains what it changes and why.

The behaviour of the lamp was worked out step by step, by comparing the lamp itself, the Smart Life app, Home Assistant and debug logs. [BACKGROUND.md](BACKGROUND.md) has the results, including the limitations that remain.

The lamp used for testing has product ID `zekgzhphux3md5mp`. It has buttons and a knob at the top instead of touch controls, a USB-A port, and no wireless charger. The packages were tested with Home Assistant 2026.11.3 through 2026.12.4.

@szhorvat uses this lamp every day and plans to keep the description working for the version he has. Fixes for other versions are welcome, but they depend on people who have those lamps and can test the changes.
