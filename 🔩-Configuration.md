## 🔹 Config.yml
```yml
Prefix: "&c&lEVENT&f&l »&r"
EventServer: "event" # Your Bungeecord Event Server Name
Duration: 300 # Events Duration In Seconds
Cost:
  Enabled: true # Withdraw Money From Players On Joining
  Cost: 15.0
Messages:
  NoPermission: "&cYou Dont Have Enough Permissions." # eventcore.admin
  AlreadyStarted: "&cThere Is A Active Event."
  NoDescription: "&dA Normal Event Has Been Started. Use \"/Event Join\" To Participate."
  EventEnd: "&dEvent Has Been Ended. No One Can Join Now."
  NoActiveEvent: "&cNo Events Are Currently Available."
  Bossbar: "&aJoin Now! &d[Desc]" # [Desc] -> Is A Specific Description Of The Event
  Offline: "&c[Player] Is Offline." # [Player] -> Is Specified Player In Args[1]
  Block: "&aBlocked [Player] From Events."
  Unblock: "&aUnblocked [Player] From Events."
  Blocked: "&cYou Can't Join Because You Are Blocked By An Administrator."
Titles:
  Title: "&cEvent Started!"
  Subtitle: "&d/Event Join"
  FadeIn: 10 # In Ticks
  Stay: 20 # In Ticks
  FadeOut: 10 # In Ticks
```
## 🔰 Description
* `Prefix "&c&lEVENT&f&l »"`: Is The Main Plugin Prefix That You'll See Everywhere.
* `EventServer: "event"`: In The Double Quotes You Must Put Your Event Server That Is Connected To BungeeCord.
* `Duration: 300` In This Part, You Must Define The Duration Of An Event. Default Is 300 Seconds.
* `Messages:` You Can Change Every Message From This Plugin In This Section.
* `Titles:` Titles Default Settings