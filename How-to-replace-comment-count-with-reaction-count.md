If you want to have not just comments shown in your post meta, but all reactions, this one is for you.

Add this code (or the library if you wish) and then call the function in your template.

    function template_ractions_for_post(){
        $comments = get_comments(array(
            'post_id' => get_the_ID(),
            'status'  => 'approve',
            'type'    => 'all',
        ));
        $reactions = count($comments);
        echo "| ";
        switch($reactions){
            case 0:
                echo "Tumbleweed";
            break;
            case 1:
                echo "One Lonely Reaction";
            break;
            default:
                echo "{$reactions} reactions";
        }
    }

Instead of saying "No comments", "One comment", "2305 comments", your post meta will show the total reactions. It will do both if you leave the comment count in the theme.