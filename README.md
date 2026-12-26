# The Stalker (Minecraft 1.20.1, Forge 47)

## Build
1. Install JDK 17.
2. Download the Forge 1.20.1 MDK from files.minecraftforge.net and unzip it.
3. Delete its `src` folder, then copy this `src`, `build.gradle` and `settings.gradle` over it (keep its gradlew and gradle folder).
4. Run `gradlew build` (Mac/Linux: `./gradlew build`).
5. Put `build/libs/stalker-1.2.0.jar` AND Simple Voice Chat (Forge 1.20.1) in your mods folder.

## Play
- Night only (it disappears at dawn). Test with `/time set night` in survival, then `/summon stalker:stalker`.
- Events: peeks from behind tree trunks, stares through glass when you are indoors, creeps up behind you.
- If it gets within about 2 blocks it grabs you, bites your head and kills you. Deal 10 damage to break free.
- `/stalker voice on|off` controls voice mimicry. Get everyone's agreement; clips are never saved to disk.

## New events (night, survival)
Test with cheats on: `/stalker event mimic|eat|praise|pile|tree`.
- mimic: wears a player's skin and name, copies you, then reveals, chases and pulls you in half.
- eat / praise: found with bodies (praise may drag one instead). Get within 9 blocks and it chases.
- Corpse piles stay in the world. Remove with `/kill @e[type=stalker:corpse]`.
