# Commands
All commands are `abstract` and are configurable in config (Instead of customization in `plugin.yml`)

## Main command
```yaml
banners:

  # ...

  # Main plugin command
  command:
    label: "enotbannerscreator"
    aliases: [ "bannerscraetor", "banners" ]
    permission:
      need: false
      value: "enotbannerscreator.editor.use"
```

## Rotate command
```yaml
banners:
 
  # ...

  # Configuring rotating banners
  rotatable:

    # Toggling rotating banners, if the feature is enabled, players will be able to create
    # new banners, and already created ones will rotate
    enabled: true

    command:
      label: "bannersrotate"
      aliases: [ "brotate" ]
    permission:
      use: "enotbanners.rotatable.use"
      bypass-amount: "enotbanners.rotatable.bypass"
      max-amount:
        "enotbanners.rotatable.vip": 5
        "enotbanners.rotatable.premium": 10
```

# Rotatable banners
This option allows you or your players to create rotating banners, you can turn this feature off or make it only available from a certain permission
```yaml
permission:
      use: "enotbanners.rotatable.use"
      bypass-amount: "enotbanners.rotatable.bypass"
      max-amount:
        "enotbanners.rotatable.vip": 5
        "enotbanners.rotatable.premium": 10
```

# Crafting (Buying)
You can allow your players to buy or craft banners (or turn this feature off)
```yaml
  # Configuring crafting (creating) banners in GUI
  crafting:

    # Banner creation mode:
    #  FREE - When player click on the banner creation button, the player gets it for free
    #  MONEY - When player click on the banner creation button, the player spends an equivalent amount of money
    #  RESOURCES - When player click on the banner creation button, an equivalent amount of
    #              resources will be taken from the player
    mode: MONEY

    permission:
      need: false
      value: "enotbanners.crafting"
    materials-cost:
      "STICK": 10
      # ...
```

# Premade banners
You can customize premade banners, you can see a large list of ready-made banners [here](https://mcgolem.com/services/banner/catalog?lang=en)
```yaml
  # Configuring premade banners
  #  You can get the values that are needed for premade banners on mcgolem:
  #  https://mcgolem.com/services/banner/catalog?lang=en
  premade:
    enabled: true
    values:
      - "paapppavcEclbLcwcf"
```