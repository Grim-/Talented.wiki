# Installation and Implementation Guide

## Installing the Mod

1. Install like any other RimWorld mod:
   - Through Steam Workshop, or
   - Manual installation into your Mods folder
   - Enable the mod in your mod list

## Adding as a Dependency

Add to your mod's About.xml:
```xml
<modDependencies>
    <li>
        <packageId>talented.core</packageId>
        <displayName>Talented Framework</displayName>
        <downloadUrl>your_download_url</downloadUrl>
    </li>
</modDependencies>
```

## Implementation Steps

1. Define Your Gene:
```xml
<Talented.TalentedGeneDef>
    <defName>MyMod_TalentGene</defName>
    <label>My Gene</label>
    <description>A gene with talents.</description>
    <geneClass>MyMod.MyCustomGene</geneClass>
    <MainTreeDef>MyMod_ActiveTree</MainTreeDef>
    <SecondaryTreeDef>MyMod_PassiveTree</SecondaryTreeDef>
</Talented.TalentedGeneDef>
```

2. Create Your Trees:
```xml
<MyMod.CustomTreeDef ParentName="Talented.UpgradeTreeDef">
    <defName>MyMod_ActiveTree</defName>
    <treeName>Combat Skills</treeName>
    <nodes>
        <li>MyMod_StartNode</li>
    </nodes>
    <availablePaths>
        <li>MyMod_MeleePath</li>
        <li>MyMod_RangedPath</li>
    </availablePaths>
</MyMod.CustomTreeDef>
```

3. Define Path Options:
```xml
<MyMod.CustomPathDef ParentName="Talented.UpgradePathDef">
    <defName>MyMod_MeleePath</defName>
    <label>Melee Mastery</label>
    <exclusiveWith>
        <li>MyMod_RangedPath</li>
    </exclusiveWith>
</MyMod.CustomPathDef>
```

4. Create Tree Nodes:
```xml
<MyMod.CustomNodeDef ParentName="Talented.UpgradeTreeNodeDef">
    <defName>MyMod_StartNode</defName>
    <position>(0,0)</position>
    <type>Start</type>
    <upgrades>
        <li>MyMod_BasicCombatUpgrade</li>
    </upgrades>
    <connections>
        <li>MyMod_MeleeNode1</li>
        <li>MyMod_RangedNode1</li>
    </connections>
</MyMod.CustomNodeDef>
```

5. Define Your Upgrades:
```xml
<MyMod.CustomUpgradeDef ParentName="Talented.UpgradeDef">
    <defName>MyMod_BasicCombatUpgrade</defName>
    <label>Combat Basics</label>
    <description>Basic combat training.</description>
    <abilityEffects>
        <li>
            <abilities>
                <li>
                    <abilityDef>MyMod_BasicStrike</abilityDef>
                </li>
            </abilities>
        </li>
    </abilityEffects>
</MyMod.CustomUpgradeDef>
```

## Key Points

1. Only the base framework Defs need to use the Talented namespace
2. You can create your own Defs by extending the Talented framework classes
3. Use your own namespace for custom implementations
4. Remember to include appropriate parent references when extending Talented Defs
5. Paths can be marked as mutually exclusive
6. Trees require at least one starting node
7. Upgrades can grant abilities, hediffs, or organs

## Common Patterns

- Start with a root node
- Branch into specialization paths
- Define exclusivity between competing paths
- Build progression through connected nodes
- Layer upgrades within nodes

That's all you need to get started! The framework handles the rest of the progression mechanics and UI display.