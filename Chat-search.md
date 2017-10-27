# Chat search
Chat search will search through the main chat window for any text that displays. Values are case insensitive, and [regular expressions](https://en.wikipedia.org/wiki/Regular_expression) are supported

# Example Usages  
Notifies anytime the user is mentioned by @Username
* `@"Username"`

Wires and Market notifications (Every res or item you sold on the market)
* `\[Market\] .* purchased`
* `Sent .* to you`
* `Wired .* to you`

Fame notifications in chat (Daily action milestones for fame hunting and Stamina)
* `You .* earning .* fame`
* `^\[\d\d:\d\d:\d\d\] You.*earning.*fame` - this one doesn't notify when someone pastes their own fame text on chat
* `You have completed .* today`
* `You have replenished .* total stamina`

Event mentions notifications (Boss kills and TS)!
* `"Username" .* Boss .* dealing`
* `With the .* from "Username"!`
* `Boss "Boss Number" joins the fray!`

Global Chat notifications
* `"Username" has leveled house items`
* `"Username" found`
* `"Username" has earned`
* `"Username" has completed`
* `GLOBAL.*"Username"`