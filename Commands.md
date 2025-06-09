Add commmands by creating a commands folder and adding files like this:

```typescript
// src/commands/category/cmd.ts
import { SlashCommandBuilder, CommandInteraction } from "discord.js"

module.exports = {
    data: new SlashCommandBuilder()
        .setName("commmand")
        .setDescription("My Command"),
    async execute(interaction: CommandInteraction) {
        await interaction.reply({ content: "Hello!" })
    },
}
```

Make sure to reply to all commands or else discord will mark your interaction as failed