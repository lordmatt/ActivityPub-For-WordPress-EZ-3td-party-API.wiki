You might want to loop through the collection of all followers and display them or something.

### Step 1 - get the collection

**For the blog:**

    $followers = Activitypub\Collection\Followers::get_many( get_current_blog_id() );

**For a user:**

    $user_id = 1; // set this to whatever user you want to do this for
    $followers = Activitypub\get_followers( $user_id )

You can now `foreach` through the list and get the ID of each follower.

    $actor = \Activitypub\Collection\Remote_Actors::get_actor($id);

This will give you a [[Fedi Follower Object]] that you can pull data from

    echo $actor->get_icon();

    