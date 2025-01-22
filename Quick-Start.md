# Setting Up Talented for Your Mod

## **Step 1: Add Talented as a Dependency**
Add the **Talented** mod as a dependency for your mod to ensure compatibility and functionality.

---

## **Step 2: Design Your Talent Tree**
Visit the [**[Talent Tree Web App](https://grim-.github.io/Talented/)**](https://grim-.github.io/Talented/) to visually design your talent tree. Connect nodes together, configure their properties, and export the design as an XML file.

- **Save the Exported File**: Place the exported XML file in your mod’s `Defs` directory.
- **Manual Creation Option**: Alternatively, you can copy and modify the example talent tree XML definitions.

---

## **Step 3: Define a `Talented.TalentedGeneDef`**
Define a `Talented.TalentedGeneDef` to manage and apply your talent tree. This definition will handle the talent mechanics and ensure the Talent tab appears in the user interface if it’s not already visible.

### Example Placeholder:
```
[Insert XML Code Block Here]
```

---

## **Step 4: Reference Your Talent Tree**
In the `TalentTrees` list within your `Talented.TalentedGeneDef`, reference the `TalentTreeDef` that you created. You can include multiple talent trees, which will all be granted by this gene.

---

## **Step 5: Test Your Talent Gene**
1. Load the game with your mod enabled.
2. Apply the newly created gene to a pawn.
3. Verify that:
   - The **Talent tab** is visible in the pawn’s interface.
   - The talent trees from the applied gene are functioning correctly.

### Notes:
Each talent tree maintains its own independent data, ensuring separation and modularity for complex setups.