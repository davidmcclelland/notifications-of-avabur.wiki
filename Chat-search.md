# Chat search
Chat search will search through the main chat window for any text that displays. Values are case insensitive, and [regular expressions](https://en.wikipedia.org/wiki/Regular_expression) are supported

# Example Usages  
Notifies anytime the user is mentioned by @Username
* `@"Username"`
* `\].*:.*Username` - notifies anytime your name is said in chat, even if not mentioned with @. Doesn't notify every time you send a message.

Wires and Market notifications (Every res or item you sold on the market)
* `\[Market\] .* purchased`
* `Sent .* to you`
* `Wired .* to you`
* `^\[[\d:]+\] \[Market\]` - Doesn't notify when someone pastes text in chat.
* `^\[[\d:]+\][^:]+ sent` - Doesn't notify when someone pastes text in chat.
* `^\[[\d:]+\][^:]+ wired` - Doesn't notify when someone pastes text in chat.


Fame notifications in chat (Daily action milestones for fame hunting and Stamina)
* `You .* earning .* fame`
* `^\[\d\d:\d\d:\d\d\] You.*earning.*fame` - this one doesn't notify when someone pastes their own fame text on chat
* `You have completed .* today`
* `You have replenished .* total stamina`
* `^\[[\d:]+\] You` - Notifies on fame, milestones, titles and items found.

Event mentions notifications (Boss kills and TS)!
* `"Username" .* Boss .* dealing`
* `With the .* from "Username"!`
* `Boss "Boss Number" joins the fray!`
* `^\[[\d:]+\] \[Event\] Boss Seventeen` - Doesn't notify when someone pastes text in chat.
* `^\[[\d:]+\] \[Event\].*Username` - Doesn't notify when someone pastes text in chat.

Global Chat notifications
* `"Username" has leveled house items`
* `"Username" found`
* `"Username" has earned`
* `"Username" has completed`
* `GLOBAL.*"Username"`
* `^\[[\d:]+\] \[GLOBAL\] Username` - Notify all globals, doesn't notify when someone pastes text in chat.