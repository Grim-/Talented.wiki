# Talent Tree System

The talent tree system provides a flexible framework for creating skill and ability progression systems. It's designed to be highly adaptable and customizable to suit different needs.

## Core Concept

The system works like a traditional talent tree where players can unlock nodes to gain new abilities and upgrades. The tree is traversed from a root node, with progression paths branching out to create meaningful choices.

## Structure

1. Tree Definition
```xml
<Talented.UpgradeTreeDef>
    <defName>MyCustomTree</defName>
    <treeName>My Talent Tree</treeName>
    <nodes>
        <li>RootNode</li>
        <!-- Additional nodes -->
    </nodes>
    <displayStrategy>VerticalLayout</displayStrategy>
    <talentPointFormula>StandardProgression</talentPointFormula>
</Talented.UpgradeTreeDef>
```

2. Node Structure
- Each node can contain multiple upgrades
- Upgrades can be unlocked sequentially or all at once
- Nodes can branch into different progression paths
- Prerequisites ensure logical progression

## Features

### Path System
- Create exclusive progression paths for specialization
- Players can choose different advancement routes
- Paths can be mutually exclusive or complementary

### Progression Types
1. Active Trees
   - Manual point investment
   - Player-driven choices
   - Specialization through path selection

2. Passive Trees
   - Automatic progression
   - Level-based unlocks
   - Path bonuses accumulate over time

### Customization Options

The system is built to be extensible:

1. Upgrade Effects
   - Ability unlocks
   - Stat modifications
   - Custom effects through hediffs
   - Organ modifications

2. Visual Layout
   - Multiple display strategies
   - Customizable node appearance
   - Flexible path visualization

3. Progression Rules
   - Custom point formulas
   - Level requirements
   - Path prerequisites

## Example Implementation

Here's a basic tree setup:

```xml
<Talented.UpgradeTreeNodeDef>
    <defName>StartingNode</defName>
    <position>(0,0)</position>
    <type>Start</type>
    <upgrades>
        <li>BasicAbility</li>
    </upgrades>
    <connections>
        <li>PathANode1</li>
        <li>PathBNode1</li>
    </connections>
</Talented.UpgradeTreeNodeDef>
```

This creates a starting node that branches into two possible progression paths, each with their own unique upgrades and requirements.

## Integration Points

The system integrates with:
- Experience gain systems
- Level progression
- Stat systems
- Ability frameworks
- Custom effect handlers

You can extend or modify any of these components to create unique progression mechanics for your mod.