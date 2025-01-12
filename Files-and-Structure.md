
A Talent tree is made up of a collection of XML files that define the tree itself `  <Talented.UpgradeTreeDef>`, the nodes on that tree `    <Talented.UpgradeTreeNodeDef>`, the upgrades on that node `<Talented.UpgradeDef>` and any paths that nodes might belong to `<Talented.UpgradePathDef>`


UpgradeTreeDef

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

This defines a new talent tree, it requires at least one start `UpgradeTreeNodeDef` specified, the other nodes are automatically found by traversing the node graph using the node connections, starting at the start nodes.



## Example of the Start node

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


the `UpgradeTreeDef` also has fields for `displayStrategy` which handles laying out the tree in different ways and `talentPointFormula` which determines when a talent point is awarded on level up, these `displayStrategy` and `talentPointFormula` are XML definitions that be changed out.

