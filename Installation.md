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
    <defName>Protean_BasicGene</defName>
    <label>Protean_BasicGene</label>
    <description>Protean_BasicGene</description>
    <geneClass>Protean.Gene_Parasite</geneClass>
    <resourceGizmoThresholds>
      <li>0.25</li>
      <li>0.5</li>
      <li>0.75</li>
    </resourceGizmoThresholds>
    <barColor>(3, 3, 138)</barColor>
    <abilities>
      <li>Protean_ToggleSuit</li>
    </abilities>
    <MainTreeDef>Active_BasicParasiteTree</MainTreeDef>
    <SecondaryTreeDef>Passive_BasicParasiteTree</SecondaryTreeDef>
    <experienceFormula>Basic_LinearXP</experienceFormula>
    <TabLabel>Talents</TabLabel>
    <experienceGainSettings>
      <experienceTypes>
        <!-- Base damage XP -->
        <li Class="Talented.DamageExperienceTypeDef">
          <baseXP>10</baseXP>
          <damageFactor>0.1</damageFactor>
        </li>
        <li Class="Talented.DamageExperienceTypeDef">
          <baseXP>10</baseXP>
          <damageFactor>0.1</damageFactor>
        </li>
        <!-- Skill specific -->
        <li Class="Talented.SkillExperienceTypeDef">
          <SkillDef>Shooting</SkillDef>
          <baseXP>2</baseXP>
        </li>
        <!-- Job specific -->
        <li Class="Talented.JobExperienceTypeDef">
          <SkillDef>HaulToCell</SkillDef>
          <baseXP>1</baseXP>
        </li>
        <!-- Verb specific -->
        <li Class="Talented.VerbExperienceTypeDef">
          <VerbClassName>Verb_BeatFire</VerbClassName>
          <baseXP>1</baseXP>
        </li>
      </experienceTypes>
    </experienceGainSettings>
  </Talented.TalentedGeneDef>
```

2. Create Your Trees:
```xml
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
```

3. Define Path Options:
```xml
  <Talented.UpgradePathDef>
    <defName>SymbiosisPath</defName>
    <pathDescription>Symbiosis Path</pathDescription>
    <exclusiveWith>
      <li>ParasitePath</li>
    </exclusiveWith>
  </Talented.UpgradePathDef>
```

4. Create Tree Nodes:
```xml
  <Talented.UpgradeTreeNodeDef>
    <defName>SymbiosisPathNode1</defName>
    <position>(23,12)</position>
    <type>Branch</type>
    <sequential>true</sequential>
    <upgrades>
      <li>SensoryEnhancementUpgrade</li>
      <li>CombatReflexesUpgrade</li>
      <li>AuxiliaryHeartUpgrade</li>
    </upgrades>
    <path>SymbiosisPath</path>
    <connections>
      <li>SymbiosisPathNode2</li>
      <li>SymbiosisPathNode3</li>
    </connections>
    <branchPaths>
      <li>
        <path>SymbiosisPathBranch1_A</path>
        <nodes>
          <li>SymbiosisPathNode2</li>
        </nodes>
      </li>
      <li>
        <path>SymbiosisPathBranch1_B</path>
        <nodes>
          <li>SymbiosisPathNode3</li>
        </nodes>
      </li>
    </branchPaths>
  </Talented.UpgradeTreeNodeDef>
```

5. Define Your Upgrades:
```xml
    <!-- Auxiliary Heart -->
    <Talented.UpgradeDef>
        <defName>AuxiliaryHeartUpgrade</defName>
        <label>Auxiliary Heart</label>
              <uiIconPath>DragonBall1</uiIconPath>
        <description>Grows an additional heart to improve blood circulation and stamina.</description>
        <parasiteLevelRequired>4</parasiteLevelRequired>
        <organEffects>
            <li>
                <addedOrganHediff>AuxiliaryHeart</addedOrganHediff>
                <isAddition>true</isAddition>
            </li>
        </organEffects>
    </Talented.UpgradeDef>

    <HediffDef ParentName="ImplantHediffBase">
        <defName>AuxiliaryHeart</defName>
        <label>auxiliary heart</label>
        <description>An additional parasitic heart has grown to support the circulatory system.</description>
        <defaultLabelColor>(0.5, 0.8, 0.5)</defaultLabelColor>
        <addedPartProps>
            <solid>true</solid>
            <partEfficiency>1.0</partEfficiency>
            <betterThanNatural>true</betterThanNatural>
        </addedPartProps>
        <stages>
            <li>
                <statOffsets>
                    <MoveSpeed>0.15</MoveSpeed>
                    <WorkSpeedGlobal>0.1</WorkSpeedGlobal>
                </statOffsets>
                <capMods>
                    <li>
                        <capacity>BloodPumping</capacity>
                        <offset>0.5</offset>
                    </li>
                </capMods>
            </li>
        </stages>
    </HediffDef>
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