> **NOTE:** It is recommended to change any flags with the in-game commands displayed in [flags](https://github.com/mrgeneralq/sleep-most/wiki/Flags#introduction-to-flags) page instead of changing directly inside config.yml.
```yaml
# WELCOME TO THE OFFICIAL SLEEP-MOST PLUGIN
# AUTHORS: MrGeneralQ, HorrendousEntity
# CONTRIBUTORS: Nozemi
# VERSION: 4.13.1
# SUPPORT NEEDED? Join our discord at --> https://discord.pseudonova.com/ WE ARE HAPPY TO HELP YOU FURTHER!
# YOU CAN FIND THE DOCS FOR THIS PLUGIN HERE --> https://mrgeneralq.gitbook.io/sleepmost/
# 
# 
# WARNING: SUPPORT IS ONLY GIVEN TO THE LATEST VERSION
update-checker-enabled: true
sleep:
  world:
    enabled: true
    calculation-method: percentage
    percentage-required: 0.5
    players-required: 5
    mob-no-target: true
    use-exempt: false
    use-afk: false
    use-bossbar: false
    use-sound-night-skipped: false
    use-sound-storm-skipped: false
    use-title-night-skipped: false
    use-title-storm-skipped: false
    exempt-creative: false
    exempt-spectator: false
    prevent-sleep: false
    prevent-phantom: false
    nightcycle-animation: false
    storm-sleep: true
    skip-delay: 0
    heal: false
    feed: false
    clock-animation: true
    allow-sleep-cmd: true
    skip-storm: true
    exempt-below-y: -1
  world2:
    enabled: false
    calculation-method: percentage
    percentage-required: 0.5
    players-required: 5
    mob-no-target: true
    use-exempt: false
    use-afk: false
    use-bossbar: false
    use-sound-night-skipped: false
    use-sound-storm-skipped: false
    use-title-night-skipped: false
    use-title-storm-skipped: false
    exempt-creative: false
    exempt-spectator: false
    prevent-sleep: false
    prevent-phantom: false
    nightcycle-animation: false
    storm-sleep: true
    skip-delay: 0
    heal: false
    feed: false
titles:
  night-skipped:
    title: '&aNight skipped'
    subtitle: '&bGood morning sunshine!'
  storm-skipped:
    title: '&eStorm skipped'
    subtitle: '&bWhat a weather...'
sounds:
  night-skipped:
    sound: UI_TOAST_CHALLENGE_COMPLETE
  storm-skipped:
    sound: ENTITY_WITHER_SPAWN
time-after-reset: 0
messages:
  prefix: '&7[&bSleep-Most&7]'
  cooldown: 10
  night-skipped: '&bThe night was skipped!'
  storm-skipped: '&bThe storm was skipped!'
  players-left-night: '&bSleeping to skip night &f[&c%sleeping%/%required%&f]&b!'
  players-left-storm: '&bSleeping to skip the storm &f[&c%sleeping%/%required%&f]&b!'
  sleep-prevented: '&cYou cannot sleep in this world!'
  no-sleep-storm: '&cYou cannot sleep during a thunderstorm'
bossbar:
  title: '&bPlayers sleeping to skip the %skip-cause% &f[&c%sleeping-count%&f/&c%sleeping-required-count%&f]'
```