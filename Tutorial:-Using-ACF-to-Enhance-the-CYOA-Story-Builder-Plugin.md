You can use [Advanced Custom Fields](https://www.advancedcustomfields.com/) (ACF) to add these entity types without adding further features to your plugin. ACF allows you to create custom fields and custom post types (CPTs) to store and display additional content types like Lore, Organizations, and Laws. This approach keeps your plugin streamlined while extending its functionality through ACF.

Below is a step-by-step tutorial on how to use ACF to add these entity types to your [CYOA Story Builder](https://github.com/sethshoultes/cyoa-interactive-story-builder) WordPress plugin.

---

# **Tutorial: Using ACF to Enhance the CYOA Story Builder Plugin**

**Objective:** Learn how to use Advanced Custom Fields (ACF) to add new entity types—such as Lore, Organizations, and Laws—to your stories created with the CYOA Story Builder plugin.

**Prerequisites:**

- WordPress installed with the [CYOA Story Builder](https://github.com/sethshoultes/cyoa-interactive-story-builder) plugin activated.
- ACF plugin installed and activated (the free version is sufficient, but ACF Pro offers more features).
- Optional: Familiarity with WordPress custom post types (CPTs) and basic theme editing.

---

## **Table of Contents**

1. [Introduction](#introduction)
2. [Installing Advanced Custom Fields](#installing-advanced-custom-fields)
3. [Planning Your Entity Types](#planning-your-entity-types)
4. [Creating Custom Post Types](#creating-custom-post-types)
5. [Adding Custom Fields with ACF](#adding-custom-fields-with-acf)
6. [Adding Content to Your New Entity Types](#adding-content-to-your-new-entity-types)
7. [Displaying Entity Information in Your Stories](#displaying-entity-information-in-your-stories)
8. [Enhancing Interactivity](#enhancing-interactivity)
9. [Conclusion](#conclusion)
10. [Additional Resources](#additional-resources)

---

## **Introduction**

The CYOA Story Builder plugin allows you to create interactive, branching narratives. By integrating ACF, you can introduce new entity types like **Lore**, **Organizations**, and **Laws**, enriching your stories with deeper world-building elements without modifying the plugin's code.

Instead of modifying the core plugin or writing custom code from scratch, you can leverage the power of **Advanced Custom Fields (ACF)**. ACF is a popular WordPress plugin that allows you to add custom fields and meta information to your posts, pages, and custom post types. By using ACF, you can create a flexible and easily maintainable way to manage various entity types without altering the CYOA Story Builder plugin itself. This approach enables you to extend the plugin's capabilities, integrate additional content types seamlessly, and keep your customization future-proof by avoiding direct changes to the plugin's code.

In this tutorial, you'll learn how to use ACF to add new entity types—such as Lore, Organizations, and Laws—to your CYOA stories. These additions will enrich the storytelling experience by allowing you to provide deeper background information, connect related entities, and add a sense of realism to the world you are creating. Whether you're looking to add historical context, define factions or groups, or establish rules and regulations within your story's world, ACF will give you the tools to do it in a structured and manageable way.

By the end of this guide, you'll have the skills to create custom post types for these new entity types, set up ACF fields to manage their data, and display them effectively within your stories. You'll also learn some tips on how to use these entities to enhance interactivity, making the story more engaging for your audience. Let's get started on expanding your storytelling toolkit!

---

## **Installing Advanced Custom Fields**

1. **Log in** to your WordPress admin dashboard.
2. Navigate to **Plugins > Add New**.
3. In the search bar, type **Advanced Custom Fields**.
4. Find the plugin by Delicious Brains and click **Install Now**.
5. Once installed, click **Activate**.

---

## **Planning Your Entity Types**

Before creating custom fields, plan out the entity types you want to add and the information each should contain.

### **Entity Type: Lore**

- **Fields:**
  - Title (default)
  - Description (default)
  - Historical Date
  - Related Characters
  - Related Locations

### **Entity Type: Organizations**

- **Fields:**
  - Name (default)
  - Description (default)
  - Leader
  - Members
  - Headquarters Location

### **Entity Type: Laws**

- **Fields:**
  - Title (default)
  - Description (default)
  - Jurisdiction
  - Penalties

---

## **Creating Custom Post Types**

To organize these entities, we'll create custom post types for each.

### **Option 1: Using a Plugin**

1. Install and activate the **Custom Post Type UI** plugin.
2. Navigate to **CPT UI > Add/Edit Post Types**.
3. For each entity, fill in the details:

   - **Lore**
     - Post Type Slug: `lore`
     - Plural Label: `Lore`
     - Singular Label: `Lore`

   - **Organizations**
     - Post Type Slug: `organization`
     - Plural Label: `Organizations`
     - Singular Label: `Organization`

   - **Laws**
     - Post Type Slug: `law`
     - Plural Label: `Laws`
     - Singular Label: `Law`

4. Save each post type.

### **Option 2: Adding Code Manually**

Add the following code to your theme's `functions.php` file or a custom plugin:

```php
function register_custom_entities() {
    // Lore
    register_post_type('lore', [
        'labels' => [
            'name' => 'Lore',
            'singular_name' => 'Lore',
        ],
        'public' => true,
        'supports' => ['title', 'editor'],
    ]);

    // Organizations
    register_post_type('organization', [
        'labels' => [
            'name' => 'Organizations',
            'singular_name' => 'Organization',
        ],
        'public' => true,
        'supports' => ['title', 'editor'],
    ]);

    // Laws
    register_post_type('law', [
        'labels' => [
            'name' => 'Laws',
            'singular_name' => 'Law',
        ],
        'public' => true,
        'supports' => ['title', 'editor'],
    ]);
}
add_action('init', 'register_custom_entities');
```

**Note:** Always back up your site before editing code.

---

## **Adding Custom Fields with ACF**

### **1. Creating Fields for Lore**

1. Navigate to **Custom Fields > Add New**.
2. Title the field group **Lore Fields**.
3. Click **Add Field** and create fields:

   - **Historical Date**
     - Field Name: `historical_date`
     - Field Type: `Date Picker`

   - **Related Characters**
     - Field Name: `related_characters`
     - Field Type: `Relationship`
     - Post Type Filter: Select relevant character post types.

   - **Related Locations**
     - Field Name: `related_locations`
     - Field Type: `Relationship`
     - Post Type Filter: Select `location` or relevant post types.

4. Under **Location**, set:

   - Show this field group if **Post Type** is equal to **Lore**.

5. Click **Publish**.

### **2. Creating Fields for Organizations**

1. Create a new field group titled **Organization Fields**.
2. Add fields:

   - **Leader**
     - Field Name: `leader`
     - Field Type: `Text`

   - **Members**
     - Field Name: `members`
     - Field Type: `Repeater`
     - Sub Fields: Add a **Member Name** field.

   - **Headquarters Location**
     - Field Name: `headquarters_location`
     - Field Type: `Post Object`
     - Post Type: `location`

3. Set Location to **Post Type** is equal to **Organization**.
4. Publish the field group.

### **3. Creating Fields for Laws**

1. Create a new field group titled **Law Fields**.
2. Add fields:

   - **Jurisdiction**
     - Field Name: `jurisdiction`
     - Field Type: `Text`

   - **Penalties**
     - Field Name: `penalties`
     - Field Type: `Textarea`

3. Set Location to **Post Type** is equal to **Law**.
4. Publish the field group.

---

## **Adding Content to Your New Entity Types**

### **1. Adding Lore Entries**

1. Navigate to **Lore > Add New**.
2. Enter a title and description.
3. Fill in the custom fields:

   - **Historical Date**: Select a date.
   - **Related Characters**: Choose from existing characters.
   - **Related Locations**: Choose relevant locations.

4. Publish the lore entry.

### **2. Adding Organizations**

1. Navigate to **Organizations > Add New**.
2. Enter the organization's name and description.
3. Fill in the custom fields:

   - **Leader**: Enter the leader's name.
   - **Members**: Add member names.
   - **Headquarters Location**: Select a location.

4. Publish the organization.

### **3. Adding Laws**

1. Navigate to **Laws > Add New**.
2. Enter the law's title and description.
3. Fill in the custom fields:

   - **Jurisdiction**: Specify where the law applies.
   - **Penalties**: Describe the consequences.

4. Publish the law.

---

## **Displaying Entity Information in Your Stories**

### **Option 1: Linking to Entity Pages**

In your story content:

1. Highlight the text where you want to link an entity.
2. Click the **Insert/Edit Link** button.
3. Search for the entity by name.
4. Select it and apply the link.

### **Option 2: Embedding Entity Details with Shortcodes**

ACF allows you to display custom field data using shortcodes.

**Syntax:**

```plaintext
[acf field="field_name" post_id="entity_post_id"]
```

**Example:**

To display a law's penalties:

```plaintext
Penalties for this law are: [acf field="penalties" post_id="123"]
```

Replace `123` with the actual post ID.

### **Option 3: Using Gutenberg Blocks**

If you're using the Gutenberg editor:

1. Install and activate the **ACF Blocks** plugin (if not already available).
2. When editing a story, add an **ACF Field** block.
3. Configure the block to display the desired field from a selected entity.

---

## **Enhancing Interactivity**

### **1. Conditional Display**

Use ACF's conditional logic to display content based on certain conditions, such as player choices or character attributes.

### **2. Front-End Forms**

Allow users to submit their own lore or organizations:

1. Use ACF's front-end form feature.
2. Create a page with the form shortcode:

   ```plaintext
   [acf_form post_id="new_post" post_type="lore"]
   ```

### **3. Custom Templates**

For advanced users, edit your theme templates to dynamically display entity information. This requires PHP and WordPress development knowledge.

---

## **Conclusion**

By leveraging ACF, you can significantly expand the storytelling capabilities of the CYOA Story Builder plugin without modifying its core functionality. This approach keeps your plugin lightweight while providing a rich, immersive experience for your readers.

---

## **Additional Resources**

- **Advanced Custom Fields Documentation**
  - [Getting Started with ACF](https://www.advancedcustomfields.com/resources/getting-started-with-acf/)
  - [ACF Shortcodes](https://www.advancedcustomfields.com/resources/shortcode/)
  - [Front-End Forms](https://www.advancedcustomfields.com/resources/acf_form/)

- **Custom Post Type UI Plugin**
  - [Plugin Page](https://wordpress.org/plugins/custom-post-type-ui/)

- **CYOA Story Builder Plugin Support**
  - Check the plugin's documentation or support forums for additional guidance.

---

**Note:** Always back up your WordPress site before making significant changes, especially when editing theme files or adding new plugins.
