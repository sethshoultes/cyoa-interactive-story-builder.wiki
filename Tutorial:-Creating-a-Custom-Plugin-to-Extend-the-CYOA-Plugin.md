Creating a custom WordPress plugin that adds new entity types—such as **Items**, **Weapons**, **Vehicles**, **Locations**, **Lore**, **Organizations**, and **Laws**—to your CYOA (Choose Your Own Adventure) Story Builder plugin using [Advanced Custom Fields](https://github.com/sethshoultes/cyoa-interactive-story-builder/wiki/Tutorial:-Using-ACF-to-Enhance-the-CYOA-Story-Builder-Plugin) (ACF). This approach allows us to extend the functionality without modifying the original plugin.

---

## **Creating the Custom Plugin**

### **Step 1: Set Up the Plugin Structure**

1. **Create a New Plugin File:**

   - Navigate to your WordPress installation's `wp-content/plugins` directory.
   - Create a new folder called `cyoa-entities`.
   - Inside this folder, create a file named `cyoa-entities.php`.

2. **Plugin Header Information:**

   In `cyoa-entities.php`, add the plugin header at the top:

   ```php
   <?php
   /*
   Plugin Name: CYOA Entities
   Description: Adds custom post types and fields for the CYOA Story Builder plugin.
   Version: 1.0
   Author: Your Name
   */
   ```

### **Step 2: Register Custom Post Types (CPTs)**

We will register CPTs for each entity type.

```php
// Prevent direct access
if ( ! defined( 'ABSPATH' ) ) {
    exit;
}

// Register custom post types
function cyoa_register_custom_post_types() {
    $entity_types = [
        'item'          => 'Item',
        'weapon'        => 'Weapon',
        'vehicle'       => 'Vehicle',
        'location'      => 'Location',
        'lore'          => 'Lore',
        'organization'  => 'Organization',
        'law'           => 'Law',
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
            'parent_item_colon'     => 'Parent ' . $plural . ':',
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
            'supports'           => [ 'title', 'editor', 'author', 'thumbnail', 'excerpt', 'comments' ],
            'show_in_rest'       => true, // Enable Gutenberg editor
        ];

        register_post_type( $slug, $args );
    }
}
add_action( 'init', 'cyoa_register_custom_post_types' );
```

**Explanation:**

- The function `cyoa_register_custom_post_types` loops through each entity type and registers a CPT with appropriate labels and arguments.
- `show_in_rest` is set to `true` to support the Gutenberg editor.
- The CPTs are made public and support features like title, editor, thumbnail, etc.

### **Step 3: Integrate Advanced Custom Fields (ACF)**

Since you want to avoid adding more features to the plugin, we'll use ACF's UI to add custom fields.

1. **Install and Activate ACF:**

   - In your WordPress dashboard, go to **Plugins > Add New**.
   - Search for **Advanced Custom Fields**.
   - Install and activate the plugin.

2. **Create Custom Field Groups:**

   - Navigate to **Custom Fields > Add New**.
   - For each entity type, create a field group.

#### **Example: Adding Fields for Items**

- **Field Group:** Item Fields
- **Location Rule:** Post Type is equal to **Item**

**Add Fields:**

1. **Item Type**

   - Field Label: **Item Type**
   - Field Name: `item_type`
   - Field Type: **Select**
   - Choices: e.g., `Consumable`, `Equipment`, `Quest Item`, etc.

2. **Rarity**

   - Field Label: **Rarity**
   - Field Name: `rarity`
   - Field Type: **Select**
   - Choices: `Common`, `Uncommon`, `Rare`, `Epic`, `Legendary`

3. **Value**

   - Field Label: **Value**
   - Field Name: `value`
   - Field Type: **Number**

4. **Description**

   - Field Label: **Description**
   - Field Name: `description`
   - Field Type: **Textarea**

**Repeat this process for other entity types, adding fields relevant to each.**

### **Step 4: Display Custom Fields in Templates**

To display the custom fields, you need to edit your theme's template files.

#### **Option 1: Using Default Templates**

If you don't have custom templates for your CPTs, WordPress will use `single.php`.

In `single.php`, you can add conditional statements to check for the post type.

**Example:**

```php
<?php
get_header();

while ( have_posts() ) :
    the_post();

    $post_type = get_post_type();

    if ( 'item' === $post_type ) {
        // Include item template
        get_template_part( 'template-parts/content', 'item' );
    } elseif ( 'weapon' === $post_type ) {
        // Include weapon template
        get_template_part( 'template-parts/content', 'weapon' );
    } else {
        // Default content
        get_template_part( 'template-parts/content', get_post_format() );
    }

endwhile;

get_footer();
```

#### **Option 2: Creating Custom Template Files**

Create a template file for each CPT.

- `single-item.php`
- `single-weapon.php`
- `single-vehicle.php`
- etc.

**Example: `single-item.php`**

```php
<?php
get_header();

while ( have_posts() ) :
    the_post();
    ?>
    <article id="post-<?php the_ID(); ?>" <?php post_class(); ?>>
        <h1><?php the_title(); ?></h1>
        <div class="item-content">
            <?php the_content(); ?>
        </div>
        <ul class="item-meta">
            <li><strong>Item Type:</strong> <?php the_field( 'item_type' ); ?></li>
            <li><strong>Rarity:</strong> <?php the_field( 'rarity' ); ?></li>
            <li><strong>Value:</strong> <?php the_field( 'value' ); ?></li>
        </ul>
    </article>
    <?php
endwhile;

get_footer();
```

**Note:** Replace `the_field( 'field_name' );` with the actual field names you've set in ACF.

### **Step 5: Using Entities in CYOA Stories**

To include entity information within your stories, you can use ACF shortcodes or create custom shortcodes.

#### **Option 1: Using ACF Shortcodes**

ACF provides a shortcode to display custom field values.

**Syntax:**

```plaintext
[acf field="field_name" post_id="123"]
```

**Example:**

In your story content:

```plaintext
You found a mysterious item: [acf field="item_type" post_id="123"]. It's known to be quite [acf field="rarity" post_id="123"] and valued at [acf field="value" post_id="123"] gold coins.
```

Replace `123` with the ID of the item post.

#### **Option 2: Creating Custom Shortcodes**

If you need more control, you can create custom shortcodes in your plugin.

**Add to `cyoa-entities.php`:**

```php
// Shortcode to display entity information
function cyoa_entity_info_shortcode( $atts ) {
    $atts = shortcode_atts( array(
        'id'   => null,
        'type' => '',
    ), $atts, 'entity_info' );

    if ( ! $atts['id'] || ! $atts['type'] ) {
        return '';
    }

    $post = get_post( $atts['id'] );

    if ( ! $post || $post->post_type !== $atts['type'] ) {
        return '';
    }

    setup_postdata( $post );

    ob_start();

    // Customize the output based on entity type
    if ( 'item' === $atts['type'] ) {
        ?>
        <div class="entity-item">
            <h2><?php the_title(); ?></h2>
            <p><?php the_field( 'description' ); ?></p>
            <ul>
                <li><strong>Type:</strong> <?php the_field( 'item_type' ); ?></li>
                <li><strong>Rarity:</strong> <?php the_field( 'rarity' ); ?></li>
                <li><strong>Value:</strong> <?php the_field( 'value' ); ?></li>
            </ul>
        </div>
        <?php
    }
    // Add cases for other entity types...

    wp_reset_postdata();

    return ob_get_clean();
}
add_shortcode( 'entity_info', 'cyoa_entity_info_shortcode' );
```

**Usage:**

```plaintext
[entity_info id="123" type="item"]
```

### **Step 6: Testing**

1. **Activate the Plugin:**

   - In your WordPress dashboard, go to **Plugins**.
   - Find **CYOA Entities** and click **Activate**.

2. **Add Content:**

   - Create new items, weapons, etc., using the new CPTs.
   - Fill in the custom fields using ACF.

3. **Include Entities in Stories:**

   - Use the ACF shortcodes or custom shortcodes within your CYOA stories to display entity information.

4. **View on Frontend:**

   - Navigate to your stories and ensure the entities display correctly.

---

## **Full Plugin Code**

Here's the complete `cyoa-entities.php` file:

```php
<?php
/*
Plugin Name: CYOA Entities
Description: Adds custom post types and fields for the CYOA Story Builder plugin.
Version: 1.0
Author: Your Name
*/

// Prevent direct access
if ( ! defined( 'ABSPATH' ) ) {
    exit;
}

// Register custom post types
function cyoa_register_custom_post_types() {
    $entity_types = [
        'item'          => 'Item',
        'weapon'        => 'Weapon',
        'vehicle'       => 'Vehicle',
        'location'      => 'Location',
        'lore'          => 'Lore',
        'organization'  => 'Organization',
        'law'           => 'Law',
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
            'parent_item_colon'     => 'Parent ' . $plural . ':',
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
            'supports'           => [ 'title', 'editor', 'author', 'thumbnail', 'excerpt', 'comments' ],
            'show_in_rest'       => true,
        ];

        register_post_type( $slug, $args );
    }
}
add_action( 'init', 'cyoa_register_custom_post_types' );

// Shortcode to display entity information
function cyoa_entity_info_shortcode( $atts ) {
    $atts = shortcode_atts( array(
        'id'   => null,
        'type' => '',
    ), $atts, 'entity_info' );

    if ( ! $atts['id'] || ! $atts['type'] ) {
        return '';
    }

    $post = get_post( $atts['id'] );

    if ( ! $post || $post->post_type !== $atts['type'] ) {
        return '';
    }

    setup_postdata( $post );

    ob_start();

    // Customize the output based on entity type
    if ( 'item' === $atts['type'] ) {
        ?>
        <div class="entity-item">
            <h2><?php the_title(); ?></h2>
            <p><?php the_field( 'description' ); ?></p>
            <ul>
                <li><strong>Item Type:</strong> <?php the_field( 'item_type' ); ?></li>
                <li><strong>Rarity:</strong> <?php the_field( 'rarity' ); ?></li>
                <li><strong>Value:</strong> <?php the_field( 'value' ); ?></li>
            </ul>
        </div>
        <?php
    }
    // Add cases for other entity types...

    wp_reset_postdata();

    return ob_get_clean();
}
add_shortcode( 'entity_info', 'cyoa_entity_info_shortcode' );
```

---

## **Additional Tips**

- **Custom Taxonomies:** You might want to add custom taxonomies (e.g., categories or tags) specific to your entities.

- **Permissions:** Adjust `capability_type` and `capabilities` in the CPT arguments if you need custom permissions.

- **Styles and Scripts:** Enqueue custom styles or scripts in your plugin to style the entity displays.

  ```php
  function cyoa_enqueue_scripts() {
      wp_enqueue_style( 'cyoa-entities-style', plugin_dir_url( __FILE__ ) . 'css/cyoa-entities.css' );
  }
  add_action( 'wp_enqueue_scripts', 'cyoa_enqueue_scripts' );
  ```

  Create a `css` folder in your plugin directory and add a `cyoa-entities.css` file for styling.

- **Error Handling:** Enhance your shortcodes with better error handling and user feedback.

- **Extensibility:** Organize your code into separate files for better maintenance as your plugin grows.

---

## **Conclusion**

By creating a custom plugin and using ACF, you've added rich, customizable entity types to your CYOA Story Builder without altering its core functionality. This method keeps your plugin lightweight and maintainable while providing the flexibility to enhance your stories with detailed content.