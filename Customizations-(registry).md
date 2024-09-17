# Customizations (registry)

CharmBar allows customizations, of course. Some available since the authentic version from Microsoft in Windows 8.x, some are made possible by us developers.

Better read notes below before you start, don't you?

# Notes

* All keys are stored in `HKCU\Software\CharmBar`.

* `HKCU` is `HKEY_CURRENT_USER`, `HKLM` is `HKEY_LOCAL_MACHINE`, and so on. Just check the Computer node's children.

* For toggles, we accept "0" (off) and "1" (on).

* For colors, we accept hex colors. Both RRGGBB and RRGGBBAA.

* We accept any types that can be casted to string (using `.ToString()` method) while keeping the right value.

* Settings are read on Charm Bar active, that means you don't need to restart the application for the changes to take effect.

* **!!!DO NOT MESS WITH REGISTRY!!!**

# Settings

Most settings here don't have any description, since their name are self-explanatory.

## Toggles

* `DisableCharmBar`: Hide the charm bar. Will raise an error if `DisableClock` is enabled too.

* `DisableClock`: Hide the clock. Will raise an error if `DisableCharmBar` is enabled too.

* `DisableTRCorner`: Disable top-right corner, which triggers Charm Bar and Clock.

* `DisableBRCorner`: Disable bottom-right corner, which triggers Charm Bar and Clock.

* `DisableNetworking`: Disable network checking in Clock.

* `DisableBattery`: Disable battery checking (if there's a battery) in Clock.

* `DisableClockInClock`: Disable Clock in Clock (lol)

* `DisableDateInClock`: Disable date in Clock

* `DisableCharmHint`: Show the full charm bar on mouse hover instead of inactive icons.

* `Disable{0}Btn`: `{0}` is one of "Search", "Share", "Start", "Devices", "Settings" (without quotes). As the name suggests, hide the specified button.

* `EnableTransparency`

## Non-toggles

* `AccentColor`: Using `system` will use the system accent color, of course.

* `{0}Btn_AniDuration`: `{0}` is one of "Search", "Share", "Start", "Devices", "Settings" (without quotes). Changes the animation of these