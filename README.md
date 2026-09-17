# No Hidden Advancements

A Minecraft Fabric mod that reveals the game's `hidden`-flagged advancements in the Advancements screen, so you can see what's left to complete instead of them staying invisible until earned.

> **Best paired with [Better Advancements](https://modrinth.com/mod/better-advancements).**
> The vanilla advancements screen only draws advancements the server sends the client (earned ones and their reachable neighbours), so on its own this mod only un-hides the `hidden`-flagged entries. Better Advancements changes the screen to render **all** advancements, and this mod complements it by revealing the hidden ones too. Install both for the full effect.

## Features

- Un-hides the normally-hidden advancements, including:
  - "How Did We Get Here?"
  - "Voluntary Exile"
  - "Hero of the Village"
  - "Arbalistic"
  - "You've Got a Friend in Me"
  - "Smells Interesting"
  - "Birthday Song"
  - "Little Sniffs"
  - "Planting the Past"
- Works in singleplayer and on servers.

![example.png](src/main/resources/assets/no-hidden-advancements/example.png)
![arbalistic.png](src/main/resources/assets/no-hidden-advancements/arbalistic.png)

## Usage

Install the mod (alongside [Better Advancements](https://modrinth.com/mod/better-advancements)) and open the Advancements screen as normal — the hidden advancements will now be shown.

## Installation

1. Install [Fabric Loader](https://fabricmc.net/use/installer/)
2. Install [Fabric API](https://modrinth.com/mod/fabric-api)
3. Install [Better Advancements](https://modrinth.com/mod/better-advancements) (strongly recommended — needed to actually render all advancements)
4. Download the mod from [Modrinth](https://modrinth.com/mod/no-hidden-advancements) or the Releases page
5. Place the jar in your `mods` folder

## Building

```bash
./gradlew clean build
```

The built jar lands in `build/libs/`. To run a dev client, use `./gradlew runClient`.

## Compatibility

- Minecraft: 26.2
- Fabric Loader: 0.19.3+
- Fabric API: 0.158.0+26.2
- Recommended: [Better Advancements](https://modrinth.com/mod/better-advancements)

## License

This mod is licensed under the MIT License. See [LICENSE](LICENSE) for details.
