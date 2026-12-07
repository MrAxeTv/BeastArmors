# Blockbench and Blender authoring

Use a typed template to get the intended category, model identity, palette and fitting landmarks. The server validates these when you import the source. Server-side authoring requires a **Java 25+ JDK**. You can model on a separate computer and upload the edited file.

## Start with a template

```text
/beastarmors model new TrailPack backpack barmesh
/beastarmors model inspect trailpack.barmesh
```

This creates an entry in `models.yml` and a template at `plugins/BeastArmors/Models/trailpack.barmesh`. Install the included `Models/beastarmors_blender.py` add-on in Blender, import the BeastArmors mesh and export your edited source to the same `Models/` folder. Choose `bbmodel` in the command for a Blockbench Generic Model instead.

Cubes, triangles and planar convex quads use the provided palette and native attachment bindings. Keep the source within 256 faces per native part and 512 faces per paired source. Animated geometry, arbitrary painted textures and custom material graphs are outside this preview's authoring format. Keep the supplied fitting mannequin as a guide.

## Publish and test

```text
/beastarmors model import TrailPack
/beastarmors model give TrailPack
/beastarmors pack send
```

The import builds and validates a complete candidate. Verify that publication succeeds before giving the model or sending the pack. A successful import updates the active catalog and Studio pickers. A failed import keeps the prior publication available. Clients see the imported design after they accept the current pack.

Back up `models.yml`, the editable `Models/` files and the current validated publication when migrating. Preserve a model's identity and category so existing issued items keep resolving to the intended appearance.
