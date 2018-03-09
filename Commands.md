Crowbot supports the following commands:

- `ping username hi there`: relay the message "hi there" to `username` when they next join the channel
- `tell username hi there`: alias for the `ping` command
- `what should I work on?`: suggest a web platform feature that could use attention
- `what should [name] review?`: suggest a random PR assigned to github user `@name` that is awaiting review
- `what does the web need?`: suggest a random web platform feature that should be investigated
- `explain [something]`: generate a graph that explains how "something" fits into the browser
- `infrastructure report`: generate a random status report for Servo's infrastructure
- `easy bug`: suggest a random easy issue to work on
- `what's new`: generate a random rumour about Servo
- `botsnack`: feed the bot
- `queue status`: report on the state of the CI queue
- `what prs needs a reviewer`: list any PRs that do not have a reviewer assigned
- `what issue should i poke`: report a random mentored issue that hasn't been updated in a while
- `watch queue`: receive a notification when the CI queue becomes empty
- `stop watching queue`: remove yourself from the users to notify when the CI queue becomes empty
