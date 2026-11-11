Here, you will need to pass in the ID of the blog you want the follower count for,

        switch_to_blog( $blog_id );
        $count = Activitypub\count_followers( 0 );
        restore_current_blog();

See also: [[Count Followers]]