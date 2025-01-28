# Node Definition Example

```xml
<Talented.TalentTreeNodeDef>
    <!-- Unique identifier for the node -->
    <defName>Node_1737940031273_9864</defName>
    
    <!-- Display name of the node -->
    <label>New Node</label>
    
    <!-- Position in the talent tree (X,Y coordinates) -->
    <position>(276,86)</position>
    
    <!-- Node type -->
    <type>Normal</type>
    
    <!-- Visual style reference -->
    <style>CapstoneNodeStyle</style>
    
    <!-- List of talents/abilities this node unlocks -->
    <upgrades>
        <li>ArmyOfTheDeadUltimate</li>
    </upgrades>
    
    <!-- Talent tree path this node belongs to -->
    <path>DeathKnightPath</path>
</Talented.TalentTreeNodeDef>
```

## Key Elements Explained

Each TalentTreeNodeDef requires:

- `defName`: A unique identifier for the node
- `label`: The display name shown in the UI
- `position`: X,Y coordinates in the talent tree
- `type`: Node classification (Normal in this case)
- `style`: References a NodeStyleDef for visual appearance
- `upgrades`: List of abilities/talents unlocked by this node
- `path`: The talent tree path this node belongs to

This example shows a node that unlocks the ArmyOfTheDeadUltimate ability in the Death Knight talent path, using the CapstoneNodeStyle for its visual appearance.