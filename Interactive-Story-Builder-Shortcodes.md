# CYOA Interactive Story Builder Shortcodes

The CYOA Interactive Story Builder plugin provides a variety of shortcodes to enhance your interactive storytelling experience. These shortcodes can be used in your posts, pages, or custom post types.

## Available Shortcodes

### Resume Reading Shortcode

**Shortcode:** [iasb_resume_reading]
**Description:** Displays a "Resume Reading" button for logged-in users to continue their story from where they left off.

Usage:
Simply add this shortcode to your post or page where you want the "Resume Reading" button to appear.

### Conditional Content Shortcode

**Shortcode:** [conditional_content]
**Description:** Displays content based on the user's current story progress or other conditions.

Attributes:
- `condition` (string): The condition to evaluate (required)
- `id` (number): The post ID to check against (optional, defaults to current post)

Usage:
```
[conditional_content condition="state_variable('example') > 5"]
  Content to show when the condition is met
[/conditional_content]
```

### State Variable Shortcode

**Shortcode:** [state_variable]
**Description:** Displays the value of a state variable in the story.

Attributes:
- `name` (string): The name of the state variable to display (required)

Usage:
```
[state_variable name="example"]
```

### Character Attribute Shortcode

**Shortcode:** [character_attribute]
**Description:** Displays the value of a character attribute.

Attributes:
- `name` (string): The name of the character attribute (required)

Usage:
```
[character_attribute name="strength"]
```

### Dynamic Content Shortcode

**Shortcode:** [dynamic_content]
**Description:** Injects dynamic content based on the specified type and ID.

Attributes:
- `type` (string): The type of content (text, image, link, video) (required)
- `id` (number): The ID of the content (e.g., post ID, attachment ID) (required)
- `class` (string): Additional CSS classes (optional)
- `title` (string): Title attribute for images (optional)
- `target` (string): Link target for links (optional, defaults to "_self")

Usage:
```
[dynamic_content type="image" id="123" class="my-image" title="Example Image"]
```

### User Story Name Shortcode

**Shortcode:** [user_story_name]
**Description:** Displays the user's story name or a default name for non-logged-in users.

Usage:
```
[user_story_name]
```

### NPC Character Name Shortcode

**Shortcode:** [npc_character_name]
**Description:** Displays an NPC character's name, optionally linked to their profile.

Attributes:
- `id` (number): The ID of the character (required if slug not provided)
- `slug` (string): The slug of the character (required if id not provided)
- `link` (string): Whether to link to the character's profile (optional, defaults to "false")

Usage:
```
[npc_character_name id="123" link="true"]
```

### Debug State Shortcode

**Shortcode:** [debug_state]
**Description:** Displays debug information about the current state (for development use).

Usage:
```
[debug_state]
```

### Test Shortcode

**Shortcode:** [test_shortcode]
**Description:** A test shortcode to check if shortcodes are working.

Usage:
```
[test_shortcode]
```

### Update Quest Progress Shortcode

**Shortcode:** [update_quest_progress]
**Description:** Updates the progress of a specified quest.

Attributes:
- `quest` (string): The name of the quest (required)
- `status` (string): The new status of the quest (required)

Usage:
```
[update_quest_progress quest="main_quest" status="completed"]
```

### Display Quest Progress Shortcode

**Shortcode:** [display_quest_progress]
**Description:** Displays the progress of a specified quest.

Attributes:
- `quest` (string): The name of the quest (required)

Usage:
```
[display_quest_progress quest="main_quest"]
```

### Quest Progress Condition Shortcode

**Shortcode:** [quest_progress_condition]
**Description:** Conditionally displays content based on quest progress.

Attributes:
- `quest` (string): The name of the quest (required)
- `status` (string): The status to check against (required)

Usage:
```
[quest_progress_condition quest="main_quest" status="completed"]
  Content to show when the quest is completed
[/quest_progress_condition]
```
