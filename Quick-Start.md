- Add the Talented mod as a dependcy of your own mod
- Visit the [Talent Tree Web App](https://grim-.github.io/Talented/) and create your talent tree by connecting the nodes together, export the XML into a .xml file, place this file somewhere in your Defs directory. (You can also always do this manually by copying the Example Talent Tree and renaming the defs.)

- Define a `Talented.TalentedGeneDef`, the `Talented.TalentedGeneDef` will manage and apply the tree.

```xml
  <Talented.TalentedGeneDef>
      <defName>MyTalentGene</defName>
      <label>Talent Gene</label>
      <description>A gene with talent tree mechanics.</description>
      <!-- Tree Configuration -->
      <MainTreeDef>GenericUpgradeTree</MainTreeDef>
      <SecondaryTreeDef>GenericUpgradeTree</SecondaryTreeDef>

      <!-- Experience System -->
      <experienceFormula>Basic_LinearXP</experienceFormula>
      <experienceGainSettings>
          <experienceTypes>
              <!-- Combat XP -->
              <li Class="Talented.DamageDealtExperienceTypeDef">
                  <baseXP>10</baseXP>
                  <damageFactor>0.1</damageFactor>
              </li>

              <li Class="Talented.DamageTakenExperienceTypeDef">
                  <baseXP>10</baseXP>
                  <damageFactor>0.1</damageFactor>
              </li>

              <!-- Skill XP -->
              <li Class="Talented.SkillExperienceTypeDef">
                  <SkillDef>Shooting</SkillDef>
                  <baseXP>2</baseXP>
              </li>

              <!-- Job XP -->
              <li Class="Talented.JobExperienceTypeDef">
                  <SkillDef>HaulToCell</SkillDef>
                  <baseXP>1</baseXP>
              </li>

              <!-- Verb XP -->
              <li Class="Talented.VerbExperienceTypeDef">
                  <VerbClassName>Verb_BeatFire</VerbClassName>
                  <baseXP>1</baseXP>
              </li>
          </experienceTypes>
      </experienceGainSettings>

      <barColor>(3, 3, 138)</barColor>
      <resourceGizmoThresholds>
          <li>0.25</li>
          <li>0.5</li>
          <li>0.75</li>
      </resourceGizmoThresholds>

      <!-- UI Configuration -->
      <TabLabel>Talents</TabLabel>
  </Talented.TalentedGeneDef>
```

- Reference your generated TalentTreeDef in either the `<MainTreeDef>` or `<SecondaryTreeDef>` tag
- Load the game up and apply the newly created gene to a Pawn, this will show the Talent tab and any trees from any talent genes, each tree has its own data and is entirely seperate.



