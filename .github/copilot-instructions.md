# GitHub Copilot Instructions for Drakken Laser Drill (Continued) Mod

## Mod Overview and Purpose

The Drakken Laser Drill (Continued) mod is an update to the original "空曜" mod, providing a new and powerful weapon in the form of the Drakken Laser Drill. This giant laser turret is designed to be infinitely upgradable through research technology, offering a unique and deadly weapon to players in the RimWorld game.

### Key Features and Systems

1. **Infinite Range**: The Drakken Laser Drill can attack enemies and structures from any distance, making it a versatile weapon.
2. **Power Consumption and Damage**: The turret causes damage based on its power consumption, which can be adjusted through research.
3. **Unlimited Upgrades**: Players can continuously upgrade the turret's power storage, damage, and armor penetration through research.
4. **Active Skills**: Two active skills can be unlocked through research, each with unique effects that enhance the turret's capabilities.
5. **Immortality Protocol**: If the turret's hit points drop to zero, it enters a repair state instead of being destroyed, allowing it to be restored to full health.
6. **Mod Settings**: Various parameters of the turret can be adjusted through the mod's settings, providing flexibility for players.
7. **Cross-Map Attacks**: The turret can attack targets on different maps, expanding its range and effectiveness.

### Control Methods

The Drakken Laser Drill can be controlled through various methods:

- **Frame Selection**: Select a starting and ending position to attack all targets within the selected range.
- **Attack All Enemies**: Automatically search and attack all enemies on the current map.
- **Auto Mode**: Automatically attack enemies when they appear.
- **Mouse Position**: Follow the mouse position to emit a laser, causing damage to nearby objects.
- **Concentrated Beam**: Attack all objects on the selected path.
- **Pulse Cannon**: Attack all objects in the selected and surrounding areas, causing a final explosion.

### Coding Patterns and Conventions

- **C# Files**: The mod's functionality is primarily implemented in C# files, which are located in the `Source` directory. Each file represents a different aspect of the turret's behavior, such as its beacon, concentrated beam, and pulse cannon.
- **XML Integration**: The mod uses XML files to define various aspects of the turret, including its research projects, translation templates, and thing definitions.

### XML Integration

The Drakken Laser Drill (Continued) mod uses XML files to define its research projects, translation templates, and thing definitions. Here are some examples of the XML files used in the mod:

- `Patches/Thing.xml`: Contains patches for the Thing class to modify its behavior.
- `Source/About.xml`: Contains information about the mod, including its dependencies.
- `Source/TranslationTemplate/ResearchProjectDef/Thing.xml`: Contains translation templates for research project definitions.
- `Source/TranslationTemplate/ResearchTabDef/Thing.xml`: Contains translation templates for research tab definitions.
- `Source/TranslationTemplate/ThingDef/Thing.xml`: Contains translation templates for thing definitions.

### Harmony Patching

The mod uses the Harmony library to patch various aspects of the RimWorld game. Here are some examples of the Harmony patches used in the mod:

- `Thing.xml`: Patches the Thing class to modify its behavior.
- `Building_DrakkenLaserDrill_Beacon_Mouse_CrossMap.cs`: Patches the beacon behavior for the mouse control method.
- `Building_DrakkenLaserDrill_Beacon_CrossMap.cs`: Patches the beacon behavior for the cross-map attack method.
- `Building_DrakkenLaserDrill_Beacon_Mouse.cs`: Patches the beacon behavior for the mouse control method without cross-map functionality.
- `Building_DrakkenLaserDrill_Beacon_ConcentratedBeam_CrossMap.cs`: Patches the concentrated beam behavior for the cross-map attack method.
- `Building_DrakkenLaserDrill_Beacon_ConcentratedBeam.cs`: Patches the concentrated beam behavior without cross-map functionality.

### Suggestions for Copilot

To ensure that the mod's functionality is fully integrated with GitHub Copilot, here are some suggestions for using Copilot:

- **C# Files**: Use Copilot to generate and modify the C# files that define the turret's behavior. Copilot can help with writing new classes, methods, and modifying existing ones.
- **XML Integration**: Use Copilot to generate and modify the XML files that define the mod's research projects, translation templates, and thing definitions. Copilot can help with writing new XML elements and modifying existing ones.
- **Harmony Patching**: Use Copilot to generate and modify the Harmony patches that modify the RimWorld game. Copilot can help with writing new patches and modifying existing ones.

By following these guidelines, you can ensure that the Drakken Laser Drill (Continued) mod is fully integrated with GitHub Copilot, providing a powerful and versatile weapon for players in the RimWorld game.

## Project Solution Guidelines
- Relevant mod XML files are included as Solution Items under the solution folder named XML, these can be read and modified from within the solution.
- Use these in-solution XML files as the primary files for reference and modification.
- The `.github/copilot-instructions.md` file is included in the solution under the `.github` solution folder, so it should be read/modified from within the solution instead of using paths outside the solution. Update this file once only, as it and the parent-path solution reference point to the same file in this workspace.
- When making functional changes in this mod, ensure the documented features stay in sync with implementation; use the in-solution `.github` copy as the primary file.
- In the solution is also a project called Assembly-CSharp, containing a read-only version of the decompiled game source, for reference and debugging purposes.
- For any new documentation, update this copilot-instructions.md file rather than creating separate documentation files.


## Temporary files

- Do not create temporary files, build output, test artifacts, or Copilot session
  folders inside the mod root.
- Store temporary artifacts under `%USERPROFILE%\CopilotTemp\[modname]`.
- Direct build and test output there as well, without changing project settings.
- Clean up task-specific temporary artifacts when finished.

## Hard rules (must follow)
- Do NOT run commands that modify the repo (no git commit, git apply, dotnet format) unless explicitly asked.
- Prefer minimal reads: read only the smallest code region needed (around the suspicious lines).
- When mentioning SonarQube issues, automatically use the SonarQube MCP service to fetch and address issues instead of making inferred fixes without querying SonarQube first.
- When mentioning the rimworld log, automatically use the Rimworld MCP service to fetch the log.

