# TalentTreeDef

The `TalentTreeDef` is a the main container for talent tree nodes, their connections and available paths.

The web app can generate these for you when you export your node arrangement.

## Example Def

```xml
  <Talented.TalentTreeDef>
    <defName>TestTree</defName>
    <treeName>A Test Talent Tree</treeName>
    <dimensions>(800,600)</dimensions>
    <handlerClass>Talented.ActiveTreeHandler</handlerClass>
    <skin></skin>
    <nodes>
      <li>ROOT_NODE</li>
    </nodes>
    <availablePaths>
      <li>MagePath</li>
      <li>WarriorPath</li>
      <li>RoguePath</li>
      <li>Lizard</li>
    </availablePaths>
    <displayStrategy>FixedPosition</displayStrategy>
    <talentPointFormula>PerLevel</talentPointFormula>
  </Talented.TalentTreeDef>
```

