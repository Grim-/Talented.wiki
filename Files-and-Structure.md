# Talent Tree System

A Talent tree is composed of multiple XML files that define different components:
- The tree structure itself (`<Talented.UpgradeTreeDef>`)
- The nodes on that tree (`<Talented.UpgradeTreeNodeDef>`)
- The upgrades available on each node (`<Talented.UpgradeDef>`)
- Any paths that nodes might belong to (`<Talented.UpgradePathDef>`)

## Tree Definition

The base tree is defined using `UpgradeTreeDef`. Here's an example:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<Defs>
  <!-- Tree Definition -->
  <Talented.UpgradeTreeDef>
    <defName>Active_BasicParasiteTree</defName>
    <dimensions>(10,10)</dimensions>
    <nodes>
      <li>ParasiteBasicMetabolism</li>
    </nodes>
    <availablePaths>
      <li>ParasitePath</li>
      <li>SymbiosisPath</li>
      <li>SymbiosisPathBranch1_A</li>
      <li>SymbiosisPathBranch1_B</li>
    </availablePaths>
    <displayStrategy>VerticalStrategy</displayStrategy>
    <talentPointFormula>PerLevel</talentPointFormula>
  </Talented.UpgradeTreeDef>
</Defs>
```

### Tree Definition Fields

- `defName`: Unique identifier for the tree
- `dimensions`: Size of the tree grid (width, height)
- `nodes`: List of starting nodes in the tree
- `availablePaths`: List of paths available in this tree
- `displayStrategy`: Controls how the tree is visually laid out
- `talentPointFormula`: Determines when talent points are awarded on level up

The tree requires at least one starting node (`UpgradeTreeNodeDef`) to be specified. Additional nodes are automatically discovered by traversing the node graph using node connections, beginning from the start nodes.

## Node Definition

Nodes are defined using `UpgradeTreeNodeDef`. Here's an example of a start node:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<Defs>
    <Talented.UpgradeTreeNodeDef>
      <defName>ParasiteBasicMetabolism</defName>
      <type>Start</type>
      <upgrades>
        <li>BasicMetabolismUpgrade</li>
      </upgrades>
      <connections>
        <li>ParasitePathNode1</li>
        <li>SymbiosisPathNode1</li>
      </connections>
    </Talented.UpgradeTreeNodeDef>
</Defs>
```

### Node Definition Fields

- `defName`: Unique identifier for the node
- `type`: Node type (e.g., "Start" for beginning nodes)
- `upgrades`: List of upgrades available at this node
- `connections`: List of nodes this node connects to

## Display Strategy and Talent Point Formula

The tree definition includes two customizable components:

1. `displayStrategy`: Controls the visual layout of the tree. This can be changed by providing different XML definitions for various layout strategies.

2. `talentPointFormula`: Determines the logic for awarding talent points during level up. Like the display strategy, this can be customized through XML definitions.

Both components can be modified by providing alternative XML definitions, allowing for flexible customization of both visual presentation and gameplay mechanics.