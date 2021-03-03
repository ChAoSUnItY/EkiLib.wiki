Ekinomy does not have deep economy behavior, instead, it's just a simple economy wrapper.

### Commands
Here are some basic commands in Ekinomy:
| Usage | Result | Permission |
|:-----:|:------:|:----:|
| /ekinomy | Shows ekinomy command ussages (Incomplete) |
| /ekinomy balance <player> | Shows your / target player's balance | 2: show others' balance |
| /ekinomy add <player> <value> | Adds amount of balance to target player | 2 |
| /ekinomy sub <player> <value> | Subtracts amount of balance from target player | 2 |
| /ekinomy pay <player> <receiver> <value> | Give amount of balance from you to receiver | 0 |
| /ekinomt set <player> <value> | Set player's balance to the given value | 2 |
| /ekinomy reset <player> | Set player's balance to initial value, see config section for more information about initial value |

### Make money
You can make money through the following ways:  
| Way | Balance (Default) | Note |
|:---:|:-------:|:---------------|
| Kill Hostile Mob | 50 |
| Kill Player | 50 | Killed player will lost equivalent balance that killer get |

### Config
If you want to change the balance players will get from the above ways, heads to your config folder in your minecraft instance folder, `ekinomy-common.toml` is the thing your're looking for, here's a list of configuration you can change:  
| Name | Default Value | Note |
|:----:|:-------------:|:----:|
| web_port | 9487 |
| store_log | false | Warning: This may generate lots of stuff on your computer, use this at your risk. |
| launch_web | false | WIP feature |
| player_killed_penalty | 50 |
| initial_balance | 100 |
| mob_kill_reward | 50 |

That's enough for you to play with this mod for now :)

Currently we don't have any trading system.