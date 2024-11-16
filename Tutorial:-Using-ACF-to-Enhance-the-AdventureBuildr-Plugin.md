You can use [Advanced Custom Fields](https://www.advancedcustomfields.com/) (ACF) to add these entity types without adding further features to your plugin. ACF allows you to create custom fields and custom post types (CPTs) to store and display additional content types like Lore, Organizations, and Laws. This approach keeps your plugin streamlined while extending its functionality through ACF.

Below is a step-by-step tutorial on how to use ACF to add these entity types to your [AdventureBuildr](https://github.com/sethshoultes/cyoa-interactive-story-builder) WordPress plugin.

---

# **Tutorial: Using ACF to Enhance the AdventureBuildr Plugin**

**Objective:** Learn how to use Advanced Custom Fields (ACF) to add new entity types—such as Lore, Organizations, and Laws—to your stories created with the AdventureBuildr plugin.

**Prerequisites:**

- WordPress installed with the [AdventureBuildr](https://github.com/sethshoultes/cyoa-interactive-story-builder) plugin activated.
- ACF plugin installed and activated (the free version is sufficient, but ACF Pro offers more features).
- Optional: Familiarity with WordPress custom post types (CPTs) and basic theme editing.

---

## **Table of Contents**

1. [Introduction](#introduction)
2. [Installing Advanced Custom Fields](#installing-advanced-custom-fields)
3. [Creating Custom Post Types](#creating-custom-post-types)
4. [Adding Custom Fields with ACF](#adding-custom-fields-with-acf)
5. [Updating the Item Template](#updating-the-item-template)
6. [Adding Entities to the Story Template](#adding-entities-to-the-story-template)
7. [Adding Content to Your New Entity Types](#adding-content-to-your-new-entity-types)
8. [Including Entities in Your Stories](#including-entities-in-your-stories)
9. [Conclusion](#conclusion)
10. [Additional Resources](#additional-resources)

---

## **Introduction**

The AdventureBuildr CYOA (Choose-Your-Own-Adventure) Story Builder plugin for WordPress empowers you to create interactive, branching narratives within the WordPress content management system. To enhance the depth and richness of your stories, you can introduce new entity types like **Items**, **Weapons**, **Vehicles**, **Locations**, **Lore**, **Organizations**, and **Laws**. By using Advanced Custom Fields (ACF), you can add these entities without modifying the core plugin, keeping your customization maintainable and future-proof.

In this tutorial, we'll walk through adding these new entities using ACF, updating your existing item template to display custom fields, and modifying your story template to include and display the new entities.

---

## **Installing Advanced Custom Fields**

1. **Log in** to your WordPress admin dashboard.
2. Navigate to **Plugins > Add New**.
3. In the search bar, type **Advanced Custom Fields**.
4. Find the plugin by WP Engine and click **Install Now**.
5. Once installed, click **Activate**.

---

## **Creating Custom Post Types**

To organize these entities, we'll create custom post types (CPTs) for each.

### **Option 1: Using a Plugin**

1. Install and activate the **Custom Post Type UI** plugin.
2. Navigate to **CPT UI > Add/Edit Post Types**.
3. For each entity, fill in the details:

   - **Items**
     - Post Type Slug: `iasb_item`
     - Plural Label: `Items`
     - Singular Label: `Item`

   - **Weapons**
     - Post Type Slug: `iasb_weapon`
     - Plural Label: `Weapons`
     - Singular Label: `Weapon`

   - **Vehicles**
     - Post Type Slug: `iasb_vehicle`
     - Plural Label: `Vehicles`
     - Singular Label: `Vehicle`

   - **Locations**
     - Post Type Slug: `iasb_location`
     - Plural Label: `Locations`
     - Singular Label: `Location`

   - **Lore**
     - Post Type Slug: `iasb_lore`
     - Plural Label: `Lore`
     - Singular Label: `Lore`

   - **Organizations**
     - Post Type Slug: `iasb_organization`
     - Plural Label: `Organizations`
     - Singular Label: `Organization`

   - **Laws**
     - Post Type Slug: `iasb_law`
     - Plural Label: `Laws`
     - Singular Label: `Law`

4. Save each post type.

### **Option 2: Adding Code Manually**

Add the following code to your theme's `functions.php` file or create a custom plugin file:

```php
function iasb_register_custom_post_types() {
    $entity_types = [
        'iasb_item'          => 'Item',
        'iasb_weapon'        => 'Weapon',
        'iasb_vehicle'       => 'Vehicle',
        'iasb_location'      => 'Location',
        'iasb_lore'          => 'Lore',
        'iasb_organization'  => 'Organization',
        'iasb_law'           => 'Law',
    ];

    foreach ( $entity_types as $slug => $singular ) {
        $plural = $singular . 's';

        $labels = [
            'name'                  => $plural,
            'singular_name'         => $singular,
            'menu_name'             => $plural,
            'name_admin_bar'        => $singular,
            'add_new'               => 'Add New',
            'add_new_item'          => 'Add New ' . $singular,
            'new_item'              => 'New ' . $singular,
            'edit_item'             => 'Edit ' . $singular,
            'view_item'             => 'View ' . $singular,
            'all_items'             => 'All ' . $plural,
            'search_items'          => 'Search ' . $plural,
            'not_found'             => 'No ' . strtolower( $plural ) . ' found.',
            'not_found_in_trash'    => 'No ' . strtolower( $plural ) . ' found in Trash.',
        ];

        $args = [
            'labels'             => $labels,
            'public'             => true,
            'publicly_queryable' => true,
            'show_in_menu'       => true,
            'query_var'          => true,
            'rewrite'            => [ 'slug' => $slug ],
            'capability_type'    => 'post',
            'has_archive'        => true,
            'hierarchical'       => false,
            'menu_position'      => null,
            'supports'           => [ 'title', 'editor', 'thumbnail', 'excerpt', 'comments' ],
            'show_in_rest'       => true, // Enable Gutenberg editor
        ];

        register_post_type( $slug, $args );
    }
}
add_action( 'init', 'iasb_register_custom_post_types' );
```

**Note:** Replace `iasb_` with your own prefix if needed. Always back up your site before editing code.

---

## **Adding Custom Fields with ACF**

We'll add custom fields to the **Item** entity as an example. Repeat similar steps for other entities.

### **1. Creating Fields for Items**

1. Navigate to **Custom Fields > Add New**.
2. Title the field group **Item Fields**.
3. Under **Location**, set:

   - Show this field group if **Post Type** is equal to **Item** (select your item CPT, e.g., `iasb_item`).

4. Click **Add Field** and create fields:

   - **Item Type**

     - Field Label: **Item Type**
     - Field Name: `item_type`
     - Field Type: **Select**
     - Choices: `Consumable`, `Equipment`, `Quest Item`, etc.

   - **Rarity**

     - Field Label: **Rarity**
     - Field Name: `rarity`
     - Field Type: **Select**
     - Choices: `Common`, `Uncommon`, `Rare`, `Epic`, `Legendary`

   - **Value**

     - Field Label: **Value**
     - Field Name: `value`
     - Field Type: **Number**

   - **Description**

     - Field Label: **Description**
     - Field Name: `description`
     - Field Type: **Textarea**

5. Click **Publish** to save the field group.

### **2. Creating Fields for Other Entities**

Repeat the process for **Weapons**, **Vehicles**, **Locations**, **Lore**, **Organizations**, and **Laws**, adding fields relevant to each entity.

---

## **Updating the Item Template**

Now, let's update your item template (`single-iasb_item.php`) to display the custom fields added via ACF.

### **1. Locate Your Item Template**

The template file is located at:

```
/wp-content/themes/your-theme/templates/single-iasb_item.php
```

### **2. Modify the Template**

We'll update the template to display the ACF fields.

```php
<?php
// templates/single-iasb_item.php
get_header();

if (have_posts()) :
    while (have_posts()) : the_post();
        ?>
        <article id="post-<?php the_ID(); ?>" <?php post_class('story_builder item_builder'); ?>>
            <!-- Title -->
            <h1 class="story-story-title"><?php the_title(); ?></h1>
            
            <!-- Featured Image (Optional) -->
            <?php if (has_post_thumbnail()) : ?>
                <div class="item-image">
                    <?php the_post_thumbnail('large', array('alt' => get_the_title())); ?>
                </div>
            <?php endif; ?>
            
            <!-- Meta Information -->
            <div class="story-story-meta item-meta">
                <?php
                // Display item type (from ACF field)
                $item_type = get_field('item_type');
                if ($item_type) {
                    echo '<span class="item-type"><strong>' . __('Type:', 'story-builder') . '</strong> ' . esc_html($item_type) . '</span>';
                }

                // Display rarity (from ACF field)
                $rarity = get_field('rarity');
                if ($rarity) {
                    echo '<span class="item-rarity"><strong>' . __('Rarity:', 'story-builder') . '</strong> ' . esc_html($rarity) . '</span>';
                }

                // Display value (from ACF field)
                $value = get_field('value');
                if ($value) {
                    echo '<span class="item-value"><strong>' . __('Value:', 'story-builder') . '</strong> ' . esc_html($value) . '</span>';
                }
                ?>
            </div>

            <!-- Content -->
            <div class="story-content item-content">
                <?php
                // Display the description from ACF field
                $description = get_field('description');
                if ($description) {
                    echo wpautop($description);
                } else {
                    the_content();
                }
                ?>
            </div>
            
            <?php
            // Allow themes/plugins to add additional content after item content
            do_action('iasb_after_item_content', get_the_ID());
            ?>
        </article>
        <?php
    endwhile;
endif;

get_footer();
?>
```

**Explanation:**

- **Meta Information:** We've added code to display the custom fields `item_type`, `rarity`, and `value` using `get_field()` provided by ACF.
- **Description:** We check if the ACF `description` field is set. If it is, we display it; otherwise, we fall back to the post content.
- **HTML Structure:** Ensure the HTML tags are correctly nested and closed.

### **3. Save the Template**

Save the changes to `single-iasb_item.php`.

---

## **Adding Entities to the Story Template**

We'll update your story template (`single-iasb_story.php`) to display the new entities associated with a story.

### **1. Locate Your Story Template**

The template file is located at:

```
/wp-content/themes/your-theme/templates/single-iasb_story.php
```

### **2. Modify the Template**

We'll add code to retrieve and display the entities associated with the story using ACF relationship fields.

#### **a. Adding ACF Relationship Fields to Stories**

First, create ACF fields to associate entities with stories:

1. Navigate to **Custom Fields > Add New**.
2. Title the field group **Story Entities**.
3. Under **Location**, set:

   - Show this field group if **Post Type** is equal to **Story** (or the CPT used for your stories).

4. Add fields:

   - **Items**

     - Field Label: **Items**
     - Field Name: `iasb_story_items`
     - Field Type: **Relationship**
     - Post Type Filter: Select **Items** (`iasb_item`)

   - **Weapons**

     - Field Label: **Weapons**
     - Field Name: `iasb_story_weapons`
     - Field Type: **Relationship**
     - Post Type Filter: Select **Weapons** (`iasb_weapon`)

   - **Vehicles**

     - Field Label: **Vehicles**
     - Field Name: `iasb_story_vehicles`
     - Field Type: **Relationship**
     - Post Type Filter: Select **Vehicles** (`iasb_vehicle`)

   - **Locations**

     - Field Label: **Locations**
     - Field Name: `iasb_story_locations`
     - Field Type: **Relationship**
     - Post Type Filter: Select **Locations** (`iasb_location`)

   - **Lore**

     - Field Label: **Lore**
     - Field Name: `iasb_story_lore`
     - Field Type: **Relationship**
     - Post Type Filter: Select **Lore** (`iasb_lore`)

   - **Organizations**

     - Field Label: **Organizations**
     - Field Name: `iasb_story_organizations`
     - Field Type: **Relationship**
     - Post Type Filter: Select **Organizations** (`iasb_organization`)

   - **Laws**

     - Field Label: **Laws**
     - Field Name: `iasb_story_laws`
     - Field Type: **Relationship**
     - Post Type Filter: Select **Laws** (`iasb_law`)

5. Publish the field group.

#### **b. Updating the Story Template**

Add code to display the entities in your `single-iasb_story.php` file.

```php
<?php
// templates/single-iasb_story.php
get_header();

if (have_posts()) :
    while (have_posts()) : the_post();

        // Existing code...

        ?>

        <!-- Existing article content -->

        <div class="story-entities">
            <?php
            // Function to display entities
            function iasb_display_entities($post_id, $field_name, $entity_label) {
                $entities = get_field($field_name, $post_id);
                if ($entities) {
                    echo '<h3>' . sprintf(__('Related %s:', 'story-builder'), $entity_label) . '</h3>';
                    echo '<ul>';
                    foreach ($entities as $entity) {
                        echo '<li><a href="' . get_permalink($entity->ID) . '">' . get_the_title($entity->ID) . '</a></li>';
                    }
                    echo '</ul>';
                }
            }

            // Display Items
            iasb_display_entities($post->ID, 'iasb_story_items', 'Items');

            // Display Weapons
            iasb_display_entities($post->ID, 'iasb_story_weapons', 'Weapons');

            // Display Vehicles
            iasb_display_entities($post->ID, 'iasb_story_vehicles', 'Vehicles');

            // Display Locations
            iasb_display_entities($post->ID, 'iasb_story_locations', 'Locations');

            // Display Lore
            iasb_display_entities($post->ID, 'iasb_story_lore', 'Lore');

            // Display Organizations
            iasb_display_entities($post->ID, 'iasb_story_organizations', 'Organizations');

            // Display Laws
            iasb_display_entities($post->ID, 'iasb_story_laws', 'Laws');
            ?>
        </div>

        <?php

        // Existing code...

    endwhile;
endif;

get_footer();
?>
```

**Explanation:**

- **Function `iasb_display_entities()`:** A helper function to reduce code repetition when displaying entities.
  - **Parameters:**
    - `$post_id`: The ID of the current story post.
    - `$field_name`: The ACF field name for the entity.
    - `$entity_label`: The label to display (e.g., 'Items', 'Weapons').
  - **Functionality:** Retrieves the entities from the ACF relationship field and displays them as a list with links to their respective pages.

- **Calling the Function:** We call `iasb_display_entities()` for each entity type, passing the appropriate field name and label.

- **HTML Structure:** Ensure that the HTML tags are correctly nested and closed.

### **3. Save the Template**

Save the changes to `single-iasb_story.php`.

---

## **Adding Content to Your New Entity Types**

### **1. Adding Items**

1. Navigate to **Items > Add New**.
2. Enter the item's title.
3. Fill in the custom fields:

   - **Item Type**
   - **Rarity**
   - **Value**
   - **Description**

4. Add a featured image if desired.
5. Publish the item.

### **2. Adding Other Entities**

Repeat similar steps for Weapons, Vehicles, Locations, Lore, Organizations, and Laws, filling in their respective custom fields.

---

## **Including Entities in Your Stories**

### **1. Associating Entities with a Story**

1. Navigate to **Stories > All Stories** and edit the story you want to enhance.
2. In the story editing screen, locate the **Story Entities** ACF fields (added earlier).
3. For each entity type, select the relevant entities using the relationship fields.
4. Update or publish the story.

### **2. Linking Entities Within Story Content**

If you want to reference entities directly within your story content, you can:

- **Insert Links:**
  - Highlight the text in the editor.
  - Click the **Insert/Edit Link** button.
  - Search for the entity by name.
  - Select it and apply the link.

- **Use Shortcodes (Optional):**
  - If you have created shortcodes for entities, you can insert them into the content.
  - Example: `[entity_info id="123" type="iasb_item"]`

---

## **Conclusion**

By updating your item and story templates and using ACF to add custom fields and relationships, you've enhanced the functionality of the AdventureBuildr plugin without modifying its core code. This approach allows you to maintain a clean, maintainable setup while enriching your stories with detailed entities that provide depth and immersion for your readers.

---

## **Additional Resources**

- **Advanced Custom Fields Documentation**
  - [Getting Started with ACF](https://www.advancedcustomfields.com/resources/getting-started-with-acf/)
  - [ACF Relationship Field](https://www.advancedcustomfields.com/resources/relationship/)
  - [Display ACF Fields in Templates](https://www.advancedcustomfields.com/resources/displaying-custom-field-values-in-your-theme/)

- **WordPress Template Hierarchy**
  - [Template Files](https://developer.wordpress.org/themes/basics/template-hierarchy/)

- **Custom Post Type UI Plugin**
  - [Plugin Page](https://wordpress.org/plugins/custom-post-type-ui/)

---

**Note:** Always back up your WordPress site before making significant changes, especially when editing theme files or adding new plugins.
