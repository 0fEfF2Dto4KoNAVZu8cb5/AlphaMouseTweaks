# Alpha Mouse Tweaks

## Modern Inventory Controls for Minecraft Alpha 1.2.6

Alpha Mouse Tweaks is a quality-of-life mod/patch that brings modern Minecraft and "Mouse Tweaks"–style inventory controls to **Minecraft Alpha 1.2.6**.

Older versions of Minecraft have very basic and sometimes frustrating inventory interactions. This project dramatically improves the vanilla experience by adding the intuitive, fluid dragging behaviors players expect from newer versions of the game.

## Features

* **Shift-Click Support:** Fast and responsive shift-clicking (includes a custom JNA fallback to fix vanilla LWJGL shift-key bugs on Linux!).
* **Left-Click Drag Distribution:** Hold left-click and drag a stack across slots to distribute items evenly.
* **Right-Click Drag:** Hold right-click and drag to drop exactly one item into each slot you pass over.
* **Double-Click Gather:** Double-click an item to instantly pull all identical items from the inventory into your cursor.
* **Single Item Gather:** Hold right-click with an empty hand to pick up only that type of item.
* **Scroll Wheel Tweaks:** Hover over an item and scroll up/down to quickly move items one by one.

## Installation

*To play the mod:*

1. Download the `.zip` file from the **Releases** tab.
2. Open your `minecraft.jar` for **Alpha 1.2.6** using an archiver like 7-Zip or WinRAR.
3. Delete the `META-INF` folder.
4. Drag and drop all of the files **inside of the zip** into the jar, overwriting the original.

### Special Note for Linux Users

Due to an old bug in Alpha's LWJGL engine, the Shift key is often not detected properly on Linux. This mod includes a custom workaround using JNA (Java Native Access) to fix this!

If you run into issues with the Shift-Click feature on Linux, add `jna.jar` to your game:
1. Download the latest `jna.jar` from the [Maven Repository](https://repo1.maven.org/maven2/net/java/dev/jna/jna/).
2. Open your `minecraft.jar` and the 'jna.jar' using an archiver like 7-Zip or WinRAR.
3. Drag and drop all of the files inside of `jna.jar` into `minecraft.jar`, overwriting the original.
4. Delete the `META-INF` folder.

*For developers:*
Check the repository for the `.patch` file to apply these edits to your own RetroMCP-Java workspace!

## Disclaimer & Contributing

This mod was developed using [RetroMCP-Java](https://github.com/MCPHackers/RetroMCP-Java), and almost entirely "vibe-coded" using AI.
I am NOT a programmer—I'm just a player who loves old-school Minecraft and wanted a better way to play the game. I am almost certain that this code is sloppy, messy, and highly inefficient... but it works!

If you are a Java developer and would like to clean this up, fix bugs, or add features, please contribute! Pull requests and code reviews are incredibly welcome.

## Credits

* Inspired by the essential modern [Mouse Tweaks](https://github.com/YaLTeR/MouseTweaks) mod by YaLTeR. *(Note: This is an independent recreation written from scratch for Alpha. Do not report bugs with this mod to the original author!)*
* Built with the help of the amazing [RetroMCP-Java](https://github.com/MCPHackers/RetroMCP-Java) toolchain.
