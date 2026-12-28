# Minecraft 26.1.2 port status

This branch is the in-progress NeoForge port of Immersive Engineering. It retains the upstream Java implementation, assets, project structure, authorship notices, and original license.

## Target toolchain

- Minecraft: 26.1.2
- NeoForge: 26.1.2.130
- Java toolchain: 25
- Gradle wrapper: 9.2.1
- ModDevGradle: 2.0.152

## Completed preparation

- Created a dedicated `26.1.2-port` branch from the upstream 1.21.1 code.
- Updated Minecraft and NeoForge version properties.
- Removed the old Parchment mapping configuration; Minecraft 26.1 supplies Mojang's parameter names.
- Updated the Gradle wrapper and Java toolchain.
- Updated the mod metadata template to the 26.1 NeoForge format.
- Updated the Mixin compatibility declaration to Java 25.
- Added a Java 25 GitHub Actions compile/test workflow for this port branch.

## Porting work still required

The version/toolchain changes do not make the mod compatible by themselves. The 1.21.1 implementation still needs API migration and runtime validation, including:

1. Finish optional integration dependency migration. JEI now points at 26.1.2 API artifacts; compile/runtime compatibility still needs verification. CC:Tweaked, Jade, The One Probe, Curios, OpenComputers, and other integrations still need compatible API coordinates and source updates.
2. Migrate core registration, lifecycle events, networking, registries, data components, recipes, and saved-data APIs.
3. Port client rendering, model loading, GUI, particles, sound, and input code.
4. Rework each accessor/coremod mixin against the 26.1.2 class layout and method signatures.
5. Port multiblock logic, wires, energy transfer, fluids, entities, tools, and world generation.
6. Regenerate and validate data assets, then run client and dedicated-server smoke tests.

Do not treat this branch as a playable release until the compile, unit, datagen, client, and dedicated-server checks pass.
