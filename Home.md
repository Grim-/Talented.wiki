# Welcome to the Talented Framework wiki! 

This framework provides a flexible and extensible talent tree system for RimWorld mods.

Built with the same principles in mind that Rimworld was built with, almost every system has Def classes and Worker classes that be changed, overridden or just used by themselves.





### Dual Tree Types
Active Trees: Traditional talent selection system
Passive Trees: Automatic unlocks based on chosen paths

### Flexible Path System
Support for mutually exclusive paths
Conditional path visibility
Hidden upgrade nodes


### Built-in Systems
* Automatic UI layout strategies
* Customizable XP formulas
* Configurable talent gain calculations
* Skinning
* Basic resource system for abilities, similar to hemogen or psyfocus.

### Core Upgrade Types
* StatEffect : Upgrade any pawn stat.
* AbilityUpgrade: Enhance or modify abilities
* HediffEffect: Add or modify health effects
* OrganEffect: Implement organ-specific modifications


### Quick Start
Installation
1. Add the framework to your mod's dependencies
2. Include the necessary references in your project


### Basic Implementation
Create your talent tree definition:


```xml
<Talented.TalentTreeDef>
<defName>Passive_BasicParasiteTree</defName>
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
<talentPointFormula>Every5Levels</talentPointFormula>
</Talented.TalentTreeDef>
```


### Experience System
Experience Formulas
The framework provides flexible experience gain formulas:
```xml
  <Talented.TalentPointFormulaDef>
      <defName>PerLevel</defName>
      <talentPointWorkerClass>Talented.StandardTalentPointWorker</talentPointWorkerClass>
  </Talented.TalentPointFormulaDef>

    <Talented.TalentPointFormulaDef>
        <defName>Every5Levels</defName>
        <talentPointWorkerClass>Talented.PeriodicTalentPointWorker</talentPointWorkerClass>
        <pointsPerPeriod>2</pointsPerPeriod>
        <levelPeriod>5</levelPeriod>
    </Talented.TalentPointFormulaDef>
```


Experience Types
The framework supports multiple types of experience gain:
```xml
    <experienceGainSettings>
      <experienceTypes>
        <!-- Base damage XP -->
            <li Class="Talented.DamageTakenExperienceTypeDef">
                <baseXP>10</baseXP>
                <damageFactor>0.1</damageFactor>
            </li>
            
            <li Class="Talented.DamageDealtExperienceTypeDef">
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
```

Ability XP Integration
Add XP gain to abilities using the XPExtension:
```xml
<AbilityDef>
<defName>Protean_ToggleSuit</defName>
  <!-- ... other ability properties ... -->
  <modExtensions>
    <li Class="Talented.XPExtension">
      <xpGain>150</xpGain>
    </li>
  </modExtensions>
</AbilityDef>
```

### Skinning System
The framework includes a comprehensive skinning system for customizing the talent tree's appearance:
```xml
<Talented.TalentTreeSkinDef>
  <defName>DefaultTreeSkin</defName>
  <label>Default Tree Skin</label>
  <description>Default visual style for upgrade trees</description>

  <!-- Background configuration -->
  <backgroundTexturePath>UI/Tree/defaultbackground</backgroundTexturePath>
  <backgroundColor>(1, 1, 1)</backgroundColor>

  <!-- Node appearance -->
  <nodeTexturePath>UI/Tree/defaultNode</nodeTexturePath>
  <nodeSize>60</nodeSize>
  <nodeSpacing>15</nodeSpacing>

  <!-- Connection appearance -->
  <defaultConnectionTexturePath>UI/Tree/defaultconnection</defaultConnectionTexturePath>
  <connectionThickness>1.5</connectionThickness>
  <showConnectionArrows>true</showConnectionArrows>
  <arrowSize>10</arrowSize>

  <!-- Color scheme -->
  <unlockedNodeColor>(0.2, 0.8, 0.2)</unlockedNodeColor>
  <availableNodeColor>(0.5, 0.5, 0.5)</availableNodeColor>
  <lockedNodeColor>(0.8, 0.2, 0.2)</lockedNodeColor>
  <pathSelectedColor>(1, 1, 0)</pathSelectedColor>
  <pathExcludedColor>(1, 0, 0)</pathExcludedColor>
  <pathAvailableColor>(1, 1, 1)</pathAvailableColor>

  <!-- Connection colors -->
  <unlockedConnectionColor>(0.2, 0.8, 0.2, 0.8)</unlockedConnectionColor>
  <activeConnectionColor>(0.8, 0.8, 0.2, 0.6)</activeConnectionColor>
  <inactiveConnectionColor>(0.5, 0.5, 0.5, 0.3)</inactiveConnectionColor>

  <!-- Text configuration -->
  <labelOffset>5</labelOffset>
  <pathLabelOffset>25</pathLabelOffset>
  <labelFont>Small</labelFont>
  <labelColor>(1, 1, 1)</labelColor>

    <!-- Toolbar configuration -->
    <toolbarHeight>35</toolbarHeight>
</Talented.TalentTreeSkinDef>
```

Gene Integration
The framework can be integrated with RimWorld's gene system:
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
Upgrade Types
Sequential vs Cumulative
* **Sequential Upgrades**: Each level replaces the previous effect
* **Cumulative Upgrades**: Effects stack with each level

Built-in Upgrade Types
* **AbilityUpgrade**: Add or modify stats
* **AbilityUpgrade**: Enhance or modify abilities
* **HediffEffect**: Add or modify health effects
* **OrganEffect**: Implement organ-specific modifications

Display Strategies
The framework provides several built-in layout strategies:
* **LinearStrategy**: Arranges nodes in a straight line
* **VerticalStrategy**: Arranges nodes vertically with branching paths
* **CircularStrategy**: Organizes nodes in a circular pattern
