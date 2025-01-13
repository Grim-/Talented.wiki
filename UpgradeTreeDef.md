# UpgradeTreeNodeDef

The `UpgradeTreeNodeDef` is a fundamental building block in the talent tree system. 

It represents individual nodes within a talent tree that players can interact with to gain upgrades and progress through different paths of development.

## Structure

```xml
<Talented.UpgradeTreeNodeDef>
    <defName>NodeIdentifier</defName>
    <type>NodeType</type>
    <upgrades>
        <li>UpgradeDefReference</li>
    </upgrades>
    <sequential>true/false</sequential>
    <connections>
        <li>ConnectedNodeDefName</li>
    </connections>
    <hide>true/false</hide>
    <prerequisitesToShow></prerequisitesToShow>
</Talented.UpgradeTreeNodeDef>
```

## Node Types

There are three distinct types of nodes in the system:

1. **Start Nodes** (`<type>Start</type>`)
   - Represent the entry points of the talent tree
   - Can have multiple start nodes for different starting locations (experimental feature)
   - Must be properly connected to subsequent nodes in the tree

2. **Branch Nodes** (`<type>Branch</type>`)
   - Special nodes that define the beginning of new branching paths
   - Hold information about newly formed branches in the talent tree
   - Used to create divergent progression paths

3. **Normal Nodes** (`<type>Normal</type>`)
   - Standard nodes that make up the majority of the talent tree
   - Connect to other nodes to form progression paths
   - Not specialized like Start or Branch nodes