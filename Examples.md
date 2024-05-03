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