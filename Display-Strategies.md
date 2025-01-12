Display Strategies
Display strategies determine how nodes are positioned within the talent tree's visual layout. Each strategy implements different algorithms for node placement and can be defined through XML.
Core Concepts
* Display strategies handle the mathematical positioning of nodes in the tree
* Each strategy must implement the `ITreeDisplayStrategy` interface
* Strategies can be defined and configured through XML
* Custom strategies must have a parameterless constructor
Built-in Strategies
Vertical Strategy
The vertical strategy arranges nodes in a top-to-bottom or bottom-to-top layout:
* Centers start nodes at the bottom/top
* Maintains consistent vertical spacing between levels
* Handles branching paths
* Supports multiple start nodes
* Controls padding and margins
Implementing Custom Strategies
Strategy Class
```csharp
public class MyCustomStrategy : ITreeDisplayStrategy
{
public Dictionary<UpgradeTreeNodeDef, Rect> PositionNodes(
List<UpgradeTreeNodeDef> nodes,
Rect availableSpace,
float nodeSize,
float spacing)
{
var positions = new Dictionary<UpgradeTreeNodeDef, Rect>();
// Your positioning logic here
return positions;
}
Copypublic void DrawToolBar(Rect toolbarRect)
{
    // Optional toolbar drawing logic
}
}
```
XML Definition
```xml
<Talented.TreeDisplayStrategyDef>
<defName>MyCustomLayout</defName>
<label>Custom Layout Strategy</label>
<description>A custom node layout strategy</description>
<strategyClass>MyMod.MyCustomStrategy</strategyClass>
</Talented.TreeDisplayStrategyDef>
```
Usage in Trees
```xml
<Talented.UpgradeTreeDef>
<defName>MyTree</defName>
<displayStrategy>MyCustomLayout</displayStrategy>
<!-- other tree properties -->
</Talented.UpgradeTreeDef>
```
Interface
```csharp
public interface ITreeDisplayStrategy
{
Dictionary<UpgradeTreeNodeDef, Rect> PositionNodes(
List<UpgradeTreeNodeDef> nodes,    // All nodes in the tree
Rect availableSpace,                // Total space available
float nodeSize,                     // Size of each node
float spacing                       // Minimum spacing between nodes
);
Copyvoid DrawToolBar(Rect toolbarRect);     // Optional toolbar
}
```