Here, you will need to pass in the ID of the blog you want the follower count for,

        switch_to_blog( $blog_id );
        $count = Activitypub\count_followers( 0 );
        restore_current_blog();

In the library, this is:

    ActivityPub\EZ3P\common_ap_alias::get_follower_count_for_other_blog($blogid)

See also: [[Count Followers]]