UpgradeTreeNodeDef

These nodes are the data for the UI element when a user clicks a talent thingy on the UI, there are three types of `UpgradeTreeNodeDef`'s 

`<type>` 

`Start`  Nodes -  These are expected to be the first nodes in the graph (if there are multiple starting locations - still in testing)

`Branch` Nodes - These are similar to a regular node except they hold information on newly formed branches.

`Normal` Nodes - These are regular nodes that aren't start nodes or nodes that define where a branching path starts.


##  <Talented.UpgradeTreeNodeDef>

```xml
    <Talented.UpgradeTreeNodeDef>
      <defName>ParasiteBasicMetabolism</defName>
      <type>Start</type>
      <upgrades>
        <li>BasicMetabolismUpgrade</li>
      </upgrades>
      <sequential>false</sequential>
      <connections>
        <li>ParasitePathNode1</li>
        <li>SymbiosisPathNode1</li>
      </connections>
      <hide>false</hide>
      <prerequisitesToShow>
      </prerequisitesToShow>
    </Talented.UpgradeTreeNodeDef>
```

`<upgrades>` a list of UpgrdeNodeDefs that specify the upgrades the user will get by spending a talent point on this node, the nodes `<sequential>` is true then each upgrade is applied one after the other, removing the older version.

```xml
      <upgrades>
        <li>BasicMetabolismUpgrade</li>
        <li>AdvancedMetabolismUpgrade</li>
        <li>FinalMetabolismUpgrade</li>
      </upgrades>
```

This might be used for example to define a series of increasing buff upgrades, the node may contain a list of three `UpgradeDef` def references, in sequential mode at level 1 you would get `BasicMetabolismUpgrade` (`<Talented.UpgradeDef>`) and at level 2 that is replaced with `AdvancedMetabolismUpgrade` (`<Talented.UpgradeDef>`) and so on, meaning the pawn in question will only ever have one of these.

With `<sequential>` false however each level would apply its upgrade one after another, with the pawn in question having all 3 active by the time they reach level 3.





## <Talented.UpgradeDef>

```xml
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
```





This is a list of UpgradeTreeNodeDefs which establishes the parent(`ParasiteBasicMetabolism`)-child (`ParasitePathNode1`, `SymbiosisPathNode1`)  relationship between nodes, this is required for layout and validation purposes.

```xml
      <connections>
        <li>ParasitePathNode1</li>
        <li>SymbiosisPathNode1</li>
      </connections>
```


Visibility
UpgradeTreeNodes can be hidden until certain other upgrades are obtained, this is mostly to allow for little surprises for the player.
