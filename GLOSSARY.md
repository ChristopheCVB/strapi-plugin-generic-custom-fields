# Generic Custom Fields

The plugin lets Strapi editors choose items from sources defined by the
application and save those choices on content entries.

## Language

**Custom field**:
A reusable Strapi field type that lets an editor choose one **Item** from
an **Item source**.

**Attribute**:
A named field on a Strapi content type that can use a **Custom field**.
Settings such as the **Default value** belong to each **Attribute**.

**Item source**:
The collection of **Items** offered by a **Custom field**, such as a fixed
list, a set of content entries, or an external catalog.

**Item**:
A choice from an **Item source** with an **Item value**, an **Item label**,
and optionally an icon.

**Item value**:
The string that identifies an **Item** within its **Item source** and is
saved on the content entry when that **Item** is selected.

**Item label**:
The text shown to editors for an **Item**. The same **Item value** can have
different labels across locales.

**Default value**:
The **Item value** a new content entry receives when no value is supplied
for the **Attribute**.
