# Welcome to the Talented Framework wiki! 

This framework provides a flexible and extensible talent tree system for RimWorld mods.

Built with the same principles in mind that Rimworld was built with, almost every system has Def classes and Worker classes that be changed, overridden or just used by themselves.


It was built to be easy to use with the [companion Web app](https://grim-.github.io/Talented/) for building trees visually.



### Tree Handler Types
Active Trees: Traditional talent selection system
Passive Trees: Automatic unlocks based on chosen paths

### Flexible Path System
Support for mutually exclusive paths
Conditional path visibility
Hidden upgrade nodes
Custom Node Unlock Rules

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
Create your talent tree definition using the handy web app, where you can visually design your trees and the upgrades and paths! [Talent Talent Tree Creator WebApp](https://grim-.github.io/Talented/)


### Experience System
Experience Formulas
The framework provides flexible experience gain formulas:

Customizable Experience Sources
The framework supports multiple types of experience gain:

Ability XP Integration
Add XP gain to abilities using the XPExtension:


### Skinning System
The framework includes a comprehensive skinning system for customizing the talent tree's appearance:


Gene Integration
The framework can be integrated with RimWorld's gene system:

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
* **FixedPositionStrategy**: Arranges nodes based on their manually set positions, generally used in combination with the Web app.
* **VerticalStrategy**: Arranges nodes vertically with branching paths
