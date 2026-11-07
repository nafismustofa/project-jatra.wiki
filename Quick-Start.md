> Before you begin make sure Jatra is installed and enabled. See [Installation](Installation). Jatra's content lives in the plugin's content folder. In the Content Browser, enable **Settings > Show Plugin Content** to see the `/Jatra` folder.

---

## 1. Set up Gameplay Tags

Jatra uses Gameplay Tags for changing between different animation sets. You need to add Gameplay Tag data table to your project.

1. Duplicate `/Jatra/Blueprints/Data/DT_Jatra_GameplayTags` data table into your project's content folder.
2. Open **Project Settings > Project > GameplayTags**. Under **Gameplay Tag Table List**, add your duplicated data table.

> Plugin updates overwrite the original data table, thats why a duplicate of the data table is advised to be used.

---

## 2.1. Use the included character

Jatra ships with a ready-to-use character that comes with the full system already set up.

1. Set **Default Pawn Class** to `/Jatra/Blueprints/BP_Jatra_Character`
2. Press play to begin.

## 2.2. Use your own character

To use your own character, Jatra retargets its animations onto your character's skeleton.

1. Create a new Blueprint class based on `/Jatra/Blueprints/BP_Jatra_RetargetedCharacter` character blueprint class.

2. Generate an **IK Retargeter** asset for your character, using `/Jatra/Characters/UEFN_Mannequin/Meshes/SKM_UEFN_Mannequin` skeletal mesh as the source. Tweak bone adjusments as necessary.

3. In your new Blueprint, set **RetargetedMesh** to your character's skeletal mesh.

4. In the Blueprint's `AC_Jatra_Retargeter` component, set **IK Retargeter** to the IK Retargetr asset you generated.

5. Open your GameMode Blueprint and set **Default Pawn Class** to your new child Blueprint.

6. Press play to begin.