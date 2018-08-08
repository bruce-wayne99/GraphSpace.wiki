## Adding a comment on graph components
- Permissions: Any user have permission to access the graph.
- For creating comment on a node/edge etc the user has to click on a button named **Add comment** present in the side panel of that graph. 
####IMG
- On clicking this button, the user will be shown a separate panel consisting of a **Comment box** where the user can select the part of the graph he/she wants to comment on and type the comment message in the space provided and click on the **submit** button.
####GIF

## Viewing added comments on graph components
- Permissions: Any user have permission to access the graph.
- For viewing comments related to the graph, the user has to click on a button named **View comments** present in the side panel of that graph.
####IMG
- On clicking **View comments** button the user will be shown a separate panel where all the comments under that graph are listed on.
####GIF

## Replying to already added comments on graph components.
- Permissions: Any user have permission to access the graph.
- For replying to comments the user has to click on the space showing **Reply..** to each comment.
- Then he has to enter the reply message and click on the button named **Reply**.
- The user has to click on **Cancel** button if he/she wants to discard the reply.
####GIF

## Real-time experience on functionality added till now.
- Since comment-system provides real-time experience using **Web-sockets** the following gifs are added to demonstrate the real-time functionality of adding comments and replying to comments.
####GIF

## Editing comment messages.
- Permissions: Only the creator of the comment.
- User can edit comment messages by clicking on the icon present in the top-right corner of the comment box and clicking on **Edit** button. After that the user can enter the new message and click on **Edit** button.
####GIF

## Resolving comment messages.
- Permissions: Only the creator of the comment.
- User can resolve comments by clicking on the icon present in the top-right corner of the comment box and clicking on **Resolve** button. After that the comments would be resolved and replies to that comment is disabled.
- Only the **topmost** comment in a comment thread can be resolved and the other comments in the thread(replies to topmost comment) cannot be resolved.
####GIF

## Deleting comment messages.
- Permissions: The creator of the comment and the owner of the graph.
- User can delete comments by clicking on the icon present in the top-right corner of the comment box and clicking on **Delete** button.
- After a delete operation the comment will be permanently lost and cannot be retrieved.
####GIF

## Re-opening comment messages.
- Permissions: Any user having permission to access the graph.
- User can re-open comments by clicking on the icon present in the top-right corner of the comment box and clicking on **Re-open** button.
- Only the resolved comments can be re-opened and replies are allowed on re-opened comments.
####GIF

## Real-time experience on functionality added till now.
- All the real-time functionality involving editing, resolving, deleting and re-opening the comments is demonstrated in this gif.
####GIF

## Comment visualization: displaying comments associated with a graph component.
- Permissions: Any user having permission to access the graph.
- A graph component can be basically a node (or) an edge (or) a subgraph of the entire graph. A user can comment on all these parts of a graph and also enter replies to these comments.
- User has the ability to filter comments to view only the comments related to a graph by clicking on the radio button **View comments related to selected graph**.
- User has to select the part of the graph on which he wishes to view the comments. Then on clicking the radio button only the comments related to that part of the graph are listed down.
####GIF

## Comment visualization: highlighting subgraph associated with a comment.
- Permissions: Any user having permission to access the graph.
- User can view the part of the graph a comment is associated with. This can be done by **hovering** over a comment.
- On hovering over a comment the part of the graph related to that comment is highlighted.
#####GIF

## Pinning comments
- Permissions: Any user having permission to access the graph.
- Similar to **bookmarks** in browsers sometimes a user might want to **pin** comments and visit them again later.
- For **pinning** comments user has to click on the icon present in the top-right corner of the comment box and click on **Pin** button.
#####GIF

## Viewing pinned comments
- Permissions: Any user having permission to access the graph.
- After pinning comments a user can see the list of all pinned comments by clicking on the radio button named **View pinned comments** which will display the list of all pinned comments.
######GIF

## Unpin pinned comments
- Permissions: Any user having permission to access the graph.
- A user can unpin a comment by clicking on the icon present in the top-right corner of the comment box and click on **Unpin** button.
- On clicking this button the comment will be removed from the list of pinned comments.
######GIF

## Pagination
- If there are many comments associated with a graph, it would be difficult for the user to scroll down to see the list of all comments.
- Therefore pagination is being introduced displaying 3 comments per page.
######GIF

## Toggle button to display resolved comments.
- Permissions: Any user having permission to access the graph.
- A user can may want to see resolved or ignore them sometimes.
- Toggling over the button named **Include resolved comments in current page** will help in including and not including the resolved comments on that particular page.
######GIF