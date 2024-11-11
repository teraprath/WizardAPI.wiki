> ℹ️ Plugin has been tested on **Paper/Purpur: 1.21, 1.21.1**
> ⚠️ This project is in development. Some features may not work correctly.

# Installation
1. Download the [latest](https://github.com/teraprath/WizardAPI/releases/latest) version and put the `WizardAPI.jar` into your `plugins/` Folder.
2. Restart your server and type /wizard to show command usage.
3. Add your own Wands & Spells using the [Development API](https://github.com/teraprath/WizardAPI/wiki/Development-API)

# Configuration
> You want to reveice update notifications? (Recommended: true)
```yaml
checkForUpdates: true
```
> Time (in milliseconds) to reset sequenz after starting spell combination.
```yaml
clickSequenz:
  timeout: 1000
```
> Edit your the [sound effect](https://jd.papermc.io/paper/1.12/index.html?org/bukkit/class-use/Sound.html) for doing spell combinations
```yaml
  sound:
    enabled: true
    type: BLOCK_NOTE_BLOCK_HAT
    volume: 0.5
    pitch: 1.1
```
> Edit the message to display your click sequenz<br>
> ℹ️ Components uses MiniMessage Format. More information about [Adventure API](https://docs.advntr.dev/) here.
```yaml
  message:
    enabled: true
    # Possible types: ACTIONBAR, TITLE
    type: TITLE
    components:
      left: "<light_purple>L"
      right: "<light_purple>R"
      empty: "<gray>_"
      spacer: " "
```
# Preview