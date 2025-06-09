In your main file do something like this:
```typescript
import { bot } from "@power-bots/powerbotlibrary"

bot.setup(__dirname)
bot.run()
```

If you would like to access the discord.js client use `bot.client`

For adding commands go to [[Commands|Commands]]