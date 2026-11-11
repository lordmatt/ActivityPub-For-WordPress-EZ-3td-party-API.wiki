Sometimes, with WebMention and ActivityPub active, something can end up trying a little too hard with assumptions that do not quite work. In those cases, your comment count might be off by a little.

In the library, some code (which is used on a production WordPress site) corrects this:

The method is `public function comment_count_corrected($count, $post_id)`

You can use this in your theme's functions.php file like that or directly.

### Step 1 - add the function or the library (this assumes function

    function comment_count_corrected($count, $post_id) {
        $comments = get_comments([
            'post_id' => $post_id,
            'status'  => 'approve',
            'type'    => 'all',
        ]);
        $comments = array_filter($comments, function($c) {
            $type = strtolower(get_comment_type($c));

            return !in_array($type, ['like', 'repost', 'boost'], true);
        });
        return count($comments);
    }

### Step 2 - add a filter call.

    add_filter('get_comments_number', 'comment_count_corrected', 10, 2);

Now everything but likes, boosts, and reposts will count as comments. Add to the array anything you want to exclude.