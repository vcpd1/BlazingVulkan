# BlazingVulkan

My personal, opinionated collection of Minecraft mods built around a **rolling-release, bleeding-edge** model.

This modpack provides sensible default game settings and prioritizes the latest versions of popular optimization and QoL mods - without bloating the game with hundreds of mods of questionable usefulness. It works both as a clean foundation if you enjoy tinkering and customizing, and as a ready-to-play setup if you just want to launch Minecraft without worrying about why it lags so much, or why Mojang still hasn't added voice chat or an easy way to connect with friends after all these years.

## Features

1. A compact, streamlined mod list focused on high performance and responsive input.
2. Quality-of-life features the game has been lacking for years.
3. Preconfigured Java flags for stable, high performance.
4. Native Wayland support on Linux and minimal input latency on Windows.
5. Gamepad support, including Steam Deck and Steam Controller 2026.
6. Play with friends without Tailscale, ZeroTier, RadminVPN, or Hamachi.
7. Out-of-the-box voice chat.

## Installation

1. Go to the **Releases** tab and download the bootstrap archive for your platform:
   - Windows: `<game-version>-v<instance-version>-blvk-bootstrap-windows.zip`
   - Linux: `<game-version>-v<instance-version>-blvk-bootstrap-linux-wayland.zip`
2. Drag and drop the archive (**without unpacking it**) into an open Prism Launcher window, or go to **Add Instance → Import → Browse...** and select the downloaded `.zip` file.
3. Go to **Prism Launcher Settings → Java → Installations → Download** and install **Java 25 (Adoptium Eclipse Temurin)**. This ensures Prism uses the open-source runtime that the mods and launch flags are tested on rather than Mojang's bundled version. *(In the future, I may switch this to automatically use Mojang's runtime to avoid manual installation, but for now it stays on Adoptium.)*
4. Click **Play**. On first launch, `packwiz` will prompt you to configure optional mods; on subsequent launches, it will check for updates and let you toggle them on or off. Click any optional mod to see why it is marked as optional.

## Common Issues

**Q: The game won't start!**  
**A:** Make sure Java is installed and properly detected in Prism Launcher: go to **Settings → Java → Detect** and check the detected version. The minimum required version for this pack is **Java 25+**.

**Q: How do I modify the modpack to add or remove mods?**  
**A:** Duplicate the instance in Prism Launcher, run an update check so Prism indexes the mod list, and edit the copy. This isn't strictly required, but it's strongly recommended so your changes don't get overwritten or force you to reinstall the pack.


## Why a Rolling-Release Model?

This modpack prioritizes the latest versions of Minecraft, mods, and loaders/APIs, phasing out older versions as quickly as possible. There are several reasons for this:

1. **Latest game and Fabric loader versions:** Game releases now ship much more frequently, making it impractical to maintain multiple major versions at once.
2. **Major backend refactoring:** Recent versions of Minecraft introduced Vulkan by default, Blaze 3D graphics improvements, and SDL for input, window management, and media handling. As a result, the game runs reliably on Wayland under Linux and integrates more cleanly with Windows. Switching to Vulkan by default is exactly what the game has needed for the past 5–7 years: it improves performance on older hardware and allows shaders on modern PCs at max settings without constant stuttering or harsh 1% / 0.1% low drops.
3. **Rapidly evolving modding ecosystem:** While the game's backend is changing this quickly, there is little point in clinging to a single version for years like the community used to do before 1.21 (e.g., 1.5.2, 1.7.10, 1.12.2, 1.20.1).
4. **Java garbage collector improvements:** Recent Java releases bring major GC upgrades - the game loads faster, uses less RAM, and crashes significantly less often. Another solid reason to leave legacy versions behind.
5. **Maintainability:** Keeping multiple game versions and loaders in sync and tagging separate releases for each takes too much time and testing effort. My workflow is simple: I test updates on a local copy first, and only then push them to this repository. Since this is a personal build, keeping a single rolling branch is the only approach that makes sense.
