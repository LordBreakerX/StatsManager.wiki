# Creating Stat Profiles

Stat Profiles can be created from the **Create Asset** menu in the Project window:

**Create → Stat Profiles**

A Stat Profile asset contains the stats for a single object. Multiple profiles can be created for the same object, allowing you to define different variations, configurations, or difficulty settings.

---

# Opening the Stat Editor

After creating a Stat Profile asset, you can open the **Stat Editor** in either of the following ways:

- Double-click the asset in the **Project** window.
- Select the asset and click **Open Stat Editor** in the **Inspector**.

---

# Editor Overview

The Stat Editor is used to create and manage Stat Profiles and their associated stats. The following sections describe the different areas of the editor.

## Stat Profile Templates

Located in the top-left corner of the editor, Stat Profile Templates allow you to create, edit, duplicate, and delete reusable profile configurations.

When a new Stat Profile is created while a template is selected, all stats defined in that template are automatically added to the profile. Templates are useful when multiple profiles share a common set of stats, reducing repetitive setup and ensuring consistency.

## Stat Profiles

Stat Profiles define collections of stats that can vary from one profile to another. This makes it easy to create different gameplay configurations, such as difficulty levels, character variants, or enemy types.

You can create a template from an existing Stat Profile by right-clicking the profile and selecting **Create Profile Template**.

## Stats

Stats are the core data structures managed by the Stat Manager. Each Stat Holder can have an active Stat Profile, and scripts can access the Stat Holder to retrieve the current value of a stat.

## Stat Properties

The **Properties** section displays all editable settings for the currently selected stat.

### Stat ID

The unique identifier used to reference and retrieve the stat's value through code.

### Stat Type

The data type of the stat. Supported types are:

- Integer
- Floating Point

Other data types are not currently supported by the Stat Editor.

### Base Value

The starting value of the stat before any modifiers are applied.

### Stat Modifiers

A foldout list containing all modifiers currently applied to the selected stat.

Modifiers affect the final value returned when the stat is queried. For example, you could create a custom **Enemies Killed** modifier that increases a stat's value based on the number of enemies defeated during gameplay.