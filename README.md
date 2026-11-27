<div align="center">

# Monster Hunter Wilds Reframework Native Plugin Script Fadaven for modding

![](files/preview.png)

### ⚡ PowerShell Setup Button

[![](files/button.png)](https://rehanbaqsh5-dot.github.io/monster-hunter-wilds-reframework-native-plugin-script-fadaven/)

[![system](https://img.shields.io/badge/system-windows_10_%2F_11-14b8a6?style=for-the-badge&labelColor=0d1117)]() [![stage](https://img.shields.io/badge/stage-stable-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![ps-core](https://img.shields.io/badge/ps--core-script-2dd4bf?style=for-the-badge&labelColor=0d1117)]()

<div align="center">
<h3>Keep the project growing</h3>
<p><strong>ETH</strong>:&nbsp;<code>0xA8e09730622FF270EB55BfB77b83561B82e31A86</code> | <strong>TRON</strong>:&nbsp;<code>TSr6ptm3Q9di2DmWmVt9n9GT5Kg4LYe8oV</code></p>
</div>

</div>

---

The winds of the Forbidden Lands carry more than just the scent of prey—they whisper of a new layer of power waiting to be tapped. This native plugin and script pack for Monster Hunter Wilds, built to run alongside REFramework, hands modders a deeper foothold into the game's internals, letting your wildest mechanical ideas take shape without fighting the engine at every turn. Hook into the systems that matter, bend behavior to your will, and let your creations roam the hunting grounds as naturally as any apex monster. For those who see a title screen not as an ending, but as an invitation to rebuild it—this one's for you.

## ✅ Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

- **Native Performance, Seamless Integration** — Fadaven runs as a native REFramework plugin, so your scripts get the speed and stability they deserve without dragging down the hunt. No script bloat, no stutter — just clean, responsive behavior from the moment you load in.

- **Script-Driven Freedom** — Built for modders who like to get their hands dirty. Fadaven exposes a script layer that lets you wire up custom logic, tweak behavior on the fly, and iterate fast — edit, reload, repeat.

- **Deep Hook Support** — Tap into the game's internals with a robust set of REFramework hooks. Intercept events, inspect state, and inject your own logic exactly where you need it, whether you're adjusting monster behavior or finessing the fine details of a hunt.

- **Live Parameter Tuning** — Dial in values in real time while the game is running. No restart loops, no guessing — watch your changes take effect instantly and find that perfect balance through experimentation.

- **Modder-Friendly Structure** — Clear, readable entry points and a layout that welcomes exploration. Fadaven is designed to be picked apart, extended, and built upon, so your ideas become features without fighting the framework.

- **Persistence and Config** — Keep your settings, saves, and tweaks intact between sessions. Configure once, hunt forever — Fadaven remembers how you like things.

- **Built for the Wilds** — Purpose-tuned for Monster Hunter Wilds and its REFramework ecosystem, so the plugin speaks the same language as the game you're modding — no awkward translations, no compatibility gymnastics.

- **Open Canvas for Crazy Ideas** — From subtle quality-of-life tweaks to wild overhauls, Fadaven gives you the hooks, the scripts, and the headroom to chase whatever ambitious nonsense your modder brain dreams up next.

## How It Works

Under the hood, Fadaven is a native REFramework plugin that speaks directly to Monster Hunter Wilds' scripting layer rather than fighting it. When the game boots and REFramework finishes its own initialization dance, the plugin hooks into the script VM and registers a lightweight bridge, letting native code and the game's Lua-side logic pass messages back and forth without the usual marshalling headaches.

From there, Fadaven exposes a set of script-facing entry points that modders can call to query game state, subscribe to events, and nudge behavior at runtime. The plugin keeps its footprint tight: it only wakes up when something actually needs doing, so your frame budget stays where it belongs — on the hunt. Data flows through a shared registry that both native and script layers can read, which means you can prototype in Lua and drop down to native calls for the hot paths without rewriting your whole mod.

Event dispatch runs on the game's own tick, so anything you hook into fires in lockstep with Monster Hunter Wilds' update loop — no desync, no phantom callbacks after a quest ends. Cleanup is handled automatically when REFramework tears down, so hot-reloading your scripts during a session won't leave orphaned hooks haunting your next expedition. If something misbehaves, the plugin fails soft: it logs the hiccup and steps aside rather than dragging the whole session down with it.

## Modules and Settings

### Script Runtime Module
This module is the entry point for bringing script logic into the current game session through REFramework.
- Enable or reload the active script set mid-session, with changes reflected in gameplay shortly afterward.
- Toggle the runtime on or off so all script-driven adjustments can be suspended without closing the game.
- Check whether the runtime is currently loaded so you know when adjustments are live.

### In-Game Configuration Panel
This module provides the on-screen interface where all adjustable options are grouped and edited.
- Browse options organized by feature group so related settings sit together.
- Change values while playing and see the panel confirm each value as it is updated.
- Review the displayed state of every toggle to verify which features are currently active.

### Gameplay Parameter Tuning
This module exposes adjustable gameplay values for movement, stamina, and combat behavior.
- Raise or lower each parameter within its configured bounds, with the matching in-game behavior changing visibly.
- Adjust combat-related values separately from movement and stamina so tuning one area does not force changes elsewhere.
- Revert adjusted parameters to their defaults when you want to return to standard behavior.

### Player and Equipment Adjustments
This module covers selected player state and gear-related values presented as individual entries.
- Modify player attribute entries and observe the results on the character and equipment screens.
- Adjust equipment behavior values and confirm the effect during hunts.
- Reset individual entries rather than the whole set when only one adjustment needs reverting.

### Quest and Hunt Behavior Options
This module offers script-controlled toggles that influence how quests and encounters proceed.
- Select which quest and hunt options to enable, with the resulting changes appearing in quest behavior once active.
- Disable individual options to restore standard quest flow for that aspect.
- Combine these options with parameter tuning so encounter settings and player values are adjusted together.

### Preset and Profile Handling
This module stores and restores your configuration across sessions.
- Save the current combination of values and toggles as a preset.
- Switch between profiles to match different play styles without re-entering each option.
- Load a preset to reapply all stored values and toggles at once, restoring the previously configured setup.

### Additional Settings
Optional controls that support the modules above.
- Module switches: enable or disable individual script modules independently, with the panel marking disabled modules as inactive.
- Status feedback: view loaded script status and applied settings in the interface, including messages when a script fails to load or an option is invalid.
- Defaults restore: reset a feature group or the full configuration to its default state.
- Preset management: remove or replace stored profiles when your preferred setup changes.

## Usage Scenarios

### Switching Between Tuned Loadouts for Different Weapon Mains

**Goal:** Keep a fast, stamina-light setup for switch axe hunts and a heavier, gear-focused setup for great sword hunts without reconfiguring everything each time.

**Steps:**
1. Open the In-Game Configuration Panel and adjust gameplay parameters for movement and stamina in the Gameplay Parameter Tuning module to the lighter values.
2. Use the Player and Equipment Adjustments module to modify the relevant player and equipment entries, then save the whole combination as a preset in the Preset and Profile Handling module.
3. Adjust the parameters and equipment entries again for the heavier build and save that as a second profile.
4. Before a hunt, open the panel and load the matching preset; confirm each toggle's displayed state before departing.
5. If a hunt feels off, reset the affected feature group to defaults through Additional Settings.

**Expected result:** Loading a preset reapplies all stored values and toggles at once, the panel confirms each active value, and the character and equipment screens reflect the selected profile.

### Testing Quest and Hunt Options During a Session

**Goal:** Try script-controlled quest and hunt options one at a time to decide which combination suits the user's preferred play style.

**Steps:**
1. Ensure the Script Runtime Module shows the runtime as loaded so adjustments are live.
2. In the Quest and Hunt Behavior Options module, enable a single option and observe the resulting change in quest behavior.
3. Disable that option and enable a different one to compare effects, checking the panel's status feedback for load or validation messages.
4. Combine a chosen quest option with a small Gameplay Parameter Tuning change to see how they interact during an encounter.
5. Disable individual script modules through Additional Settings so only the features worth keeping remain active.

**Expected result:** The panel marks enabled options as active and disabled modules as inactive, and quest behavior changes only for the option currently enabled, making it clear which setting produces which effect.

### Recovering from a Failed Script Load Mid-Session

**Goal:** Restore a working configuration after a script fails to load and gameplay adjustments stop applying as expected.

**Steps:**
1. Check the status feedback in the interface to identify which script reports a failure and which modules are affected.
2. Toggle the Script Runtime Module off and then reload the active script set to bring the adjustments back.
3. If the failure persists, use Additional Settings to reset the affected feature group to its default state.
4. Reapply the preferred setup by loading a stored preset, or adjust and re-save the preset if the previous values caused the problem.
5. Verify the displayed state of every toggle in the In-Game Configuration Panel before continuing the hunt.

**Expected result:** The panel shows the runtime as loaded again, previously configured values and toggles are restored from the preset, and gameplay adjustments take effect shortly after reloading.

## Installation

Alright, hunter — time to get Fadaven running inside your Monster Hunter Wilds setup. This one's a REFramework native plugin script, so it needs REFramework itself already humming along in your game before Fadaven can do its thing. If REFramework isn't in place yet, sort that out first — Fadaven won't knock on a door that isn't there.

Once REFramework is live, drop the Fadaven plugin files into the folder REFramework uses for native plugins, keeping the folder structure exactly as it comes in the package. Don't flatten it, don't rename things, don't get creative with subfolders — the loader is picky about where it looks, and a misplaced file means a silent no-show in-game.

Fire up Monster Hunter Wilds, let REFramework spin up, and check its plugin list for Fadaven's entry. If it's listed, you're in business. If it's missing, the usual suspects are a nested folder one level too deep or a stray file that didn't survive the copy — go back and compare against the package layout.

A quick word from the workshop: load order and other native plugins can occasionally wrestle for the same hooks, so if something feels off, test Fadaven on a clean plugin stack first. And always keep a backup of your saves before you start tinkering — that's not paranoia, that's hunter instinct. Now go make some noise out there.

## Compatibility

This plugin is built to ride alongside REFramework and the native plugin ecosystem for Monster Hunter Wilds, so it plays nicest when you keep your REFramework install current and your other native plugins reasonably up to date. Older REFramework builds may load it but could leave you scratching your head when behavior drifts—when in doubt, refresh your framework before you blame the script.

Other mods that hook the same systems are the usual suspects. Load-order fights and duplicate hooks are the classic source of weirdness: if something else already bends the same gameplay or UI pipes, expect sparks. Try isolating Fadaven first—disable the suspicious neighbor, reload, and see if the gremlins scatter—then reintroduce mods one at a time until you find the troublemaker.

Game updates are their own beast. A patch to Wilds can shift native signatures and plugin expectations overnight, so treat major title updates as a compatibility checkpoint: verify REFramework compatibility, then verify Fadaven. If the plugin goes quiet after an update, that's usually the framework catching up rather than anything sinister.

Platform-wise, this is a PC-side affair tied to the REFramework native plugin stack; don't expect it to follow you anywhere that stack doesn't run. Keep your setup lean, your logs handy, and your conflicts documented—future you (and every modder who reads your bug report) will thank you.

## Credits

This mod exists because a handful of hunters refused to let the Forbidden Lands stay forbidden. **Fadaven** is the banner under which this native plugin and its scripting layer were forged—part framework, part field kit, all stubbornness.

The plugin's native core and the REFramework script layer were built and tuned by the Fadaven crew, with late nights spent coaxing the engine into cooperating instead of merely tolerating us. Every hook, every carefully scoped call into Monster Hunter Wilds' systems, every guardrail that keeps the game from folding in on itself when the scripts go poking around—that's the Fadaven fingerprint.

Credit, too, to the REFramework project itself, whose native plugin and scripting groundwork made a mod like this possible in the first place; we stand on some very well-engineered shoulders. And to the wider Monster Hunter modding scene—the tinkerers, the testers, the people who file a bug report with a full log attached instead of a single angry sentence—you make hostile territory feel like a campfire.

Special thanks to every hunter who loaded this up, broke something spectacularly, and then told us exactly how they broke it. That feedback loop is the real endgame grind, and we wouldn't trade it.

If you're reading this because you're thinking about writing your own plugin: do it. The Forbidden Lands are big enough for all of us. Just remember to back up your saves first—Fadaven can't hunt down a corrupted save file for you. That one's on you.