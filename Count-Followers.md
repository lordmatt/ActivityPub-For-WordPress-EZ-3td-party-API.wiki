You can get the count of followers for a user by passing in the User's ID:

    $user13FollowerCount =Activitypub\count_followers( 13 );

or you can get the blog's follower count by passing zero.

    $blogFollowerCount = Activitypub\count_followers( 0 );