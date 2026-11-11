Facepile is what WebMention calls the avatars shown for mentions and other reactions. ActivityPub uses this hook to show boosts and likes. However, depending on your configuration, the Facepile might not show up or you may need to turn it off to make replies or mentions appear as comments.

This is the fix.

### Step 1 - Ensure you have WebMention installed.

Just nab the WebMention plugin via your usual install method.

### Step 2 - Adjust the WebMention settings

In the WebMention plugin settings, uncheck the "separate mentions into a facepile" option

### Step 3a - use the library

The library provides a template function.

    <?php ActivityPub\EZ3P\common_ap_alias::template_output_facepile(); ?>

### Step 3a - use the snippet

        if ( is_callable( [ '\Webmention\Comment_Walker', 'show_separated_reactions' ] ) ) {
            \Webmention\Comment_Walker::show_separated_reactions();
        }
