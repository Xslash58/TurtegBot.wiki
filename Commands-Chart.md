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
| add | | Searches and adds an emote from the specified, case-sensitive text. You have to add "turtegbot" as a 7TV editor. | #add (emote name) | 7TV Editor (7TV) |
| remove | | Bulk removes emotes from the specified, case-sensitive text. You have to add "turtegbot" as a 7TV editor. | #remove (emote) [emote] [...] | 7TV Editor (7TV) |
| yoink | | Adds specified emotes from another channel. | #yoink (emote) [emote] [...] #(channel) | 7TV Editor (7TV) |
| alias | | Aliases an emote from the specified, case-sensitive text. You have to add "turtegbot" as a 7TV editor. | #alias (emote) (newName) | 7TV Editor (7TV) |
| editor | | Adds or removes someone as a 7TV editor. | #editor (add/remove) (username) | 7TV Editor (7TV) |
| cosmetics | | Shows all of the specified user 7TV cosmetics | #cosmetics (username) | 0 |