# [WARNING] This view is outdated.

# Economy
| Command | Aliases | Description | Example | Required power |
| --- | --- | -------- | ----- | -- |
| turtle | turtul | Collect your turtles! or loose some of them... | #turtle | 0 |
| turtles | | Check your/someone economy profile. | #turtles [username] | 0 |
| cooldownreset | cdr | Reset #turtle command cooldown. | #cooldownreset | 0 |
| give | | Share your turtles with others! | #give (username) (turtles) | 0 |
| bet | | Double your turtles. (or lose them?) | #bet (turtles) (blue/red) | 0 |
| setturtles | | Set someone turtles | #setturtles (username) (turtles) | 10 (Admin) |

# Moderation
| Command | Aliases | Description | Example | Required power |
| --- | --- | -------- | ----- | -- |
| pyramid | | Make a pyramid out of text! | #pyramid (size: integer) (text: string) | Moderator, Broadcaster |
| spam | | Spam a specified text! | #spam (size: integer) (text: string) | Moderator, Broadcaster |
| fill | | Fill chat with specified text! | #spam (text: string) | Moderator, Broadcaster |
| language | lang | Change CHAT ROOM language (not only for you).<br>Available languages: en-US, pl-PL <br> Contribute to translations on [crowdin](https://crowdin.com/project/turtegbot). | #lang (language code) | Moderator, Broadcaster |
| enable | | Enable disabled commands in your chat room! | #enable (command) | Moderator, Broadcaster |
| disable | | Disable commands in your chat room! | #disable (command) | Moderator, Broadcaster |
| dinkdonk | | Ping everyone in chat | #dinkdonk | Moderator, Broadcaster |

# 7TV
| Command | Aliases | Description | Example | Required power |
| --- | --- | -------- | ----- | -- |
| add | | Bulk searches and adds emotes from the specified, case-sensitive texts. You have to add "turtegbot" as a 7TV editor. | #add (emote) [emote] [...] [Search Filters] | 7TV Editor (7TV) |
| remove | | Bulk removes emotes from the specified, case-sensitive text. You have to add "turtegbot" as a 7TV editor. | #remove (emote) [emote] [...] | 7TV Editor (7TV) |
| yoink | | Adds specified emotes from another channel. | #yoink (emote) [emote] [...] #(channel) | 7TV Editor (7TV) |
| alias | | Aliases an emote from the specified, case-sensitive text. You have to add "turtegbot" as a 7TV editor. | #alias (emote) (newName) | 7TV Editor (7TV) |
| editor | | Adds or removes someone as a 7TV editor. | #editor (add/remove) (username) | 7TV Editor (7TV) |
| cosmetics | | Shows all of the specified user 7TV cosmetics | #cosmetics (username) | 0 |
| search | | Searches and displays 10 first emotes from the specified parameters. | #search (emote name) [Search Filters] | 7TV Editor (7TV) |

# Misc
| Command | Aliases | Description | Usage | Required power |
| --- | --- | -------- | ----- | -- |
| afk | | Start your AFK status with a reason if you wish. Your status will automatically end if you send any message in a chat where TurtegBot is active. | #afk [reason] | 0 |
| pingme | | | | 0 |
| founders | | Check channel founders | #founders [channel] | 0 |
| mods | | Check channel moderators | #mods [channel] | 0 |
| vips | | Check channel VIPs | #vips [channel] | 0 |
| follows | | Check channel follows | #follows [channel] | 0 |
| random | | Let the bot choose a random option! options have to be separated with '\|' <br> Example: #random option 1\|option 2\|option 3 | #random (options) | 0 |
| google | | Search google! (returns google search URL) | #google (query) | 0 |
| join | | Add bot to your channel! | #join | 0 |
| part | leave | Remove the bot from your channel. Goodbye! | #part | 0 |
| ping | | Check if the bot is working. | #ping | 0 |
| pong | | pong | #pong | 0 |
| help | | | | 0 |
| uptime | |  | | 0 |
| about | bot | About the bot | #about | 0 |
| poduszkowiec | | GIGACHAD | #poduszkowiec | 0 |
| role | | Displays user role/power in Channel and Global(bot) context | #role [username] | 0 |
| report | | This command can be used to report various issues with Turtegbot. Don't hesitate to use it! | #report (message) | 0 |
| inspireme | | | | 0 |
| cat | | | | 0 |
| dog | | | | 0 |
| calc | | | | 0 |