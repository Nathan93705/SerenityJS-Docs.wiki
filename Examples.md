## Registering A Slash Command
```ts
for (const world of serenity.worlds.getAll()) {
	world.commands.register("tps", "Gets the server TPS", () => {
		return {
			message: `Server TPS: ${serenity.tps}`
		}
	})
}
```

--- 

## Broadcasting message (with `TextPacket`)
```ts
import { ChatTypes, Text } from '@serenityjs/bedrock-protocol';
import type { Serenity } from '@serenityjs/serenity';

function Broadcast(message: string, serenity: Serenity): void {
	const pkt = new Text();
	pkt.type = ChatTypes.Raw;
	pkt.message = message;
	for (const [, session] of serenity.network.sessions) {
		session.send(pkt);
	}
}
```

--- 

## Getting XUID / IP On Login
```ts
import { Packet } from '@serenityjs/bedrock-protocol';

serenity.network.on(Packet.Login, ({ session })=>{
	const ip = session.identifier.address //Grabs Ip
	let player = session.player //Grabs The Player Actor 
	const xuid = player.xuid //Grabs The Xuid From Actor
	const username = player.username //Grabs The Username From Actor
	console.log(`Connection: ${username}> IP=${ip}, XUID=${xuid}`); //Logs Info To Console
})
```
