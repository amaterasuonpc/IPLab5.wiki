Welcome to Yellow Team github page. This is the most important team out there because we're doing facebook and instagram modules. Le't face it, who doesn't have an account on facebook or Instagram?

**Facebook module** will be able to:

| Requirement   |  What happens  |   Expected run time      | 
|---------------|----------------|:------------------------:|
| Instantiate |  The app will generate a token to use for later queries | Will depend on user |
| Query facebook database |   The app will connect to facebook and query a certain post  | at most 1.0s / post required |
| Send content to facebook database | The app will connect to facebook and send certain informations | at most 0.5s / row of content |

Query content capabilities: 
* query the number of likes of a post;
* query the number of shares;
* query the number of comments;
* query the comments;
* query the average number of likes;
* query the average number of comments;
* query the average number of shares of a profile;

Post content capabilities:
* select who to share it with (only friends, close friends ... );
* select a time when to post it;

**Instagram module** will be able to:

| Requirement   |  What happens  |   Expected run time      | 
|---------------|----------------|:------------------------:|
| Instantiate |  The app will generate a token to use for later queries | Will depend on user |
| Query instagram database |   The app will connect to instagram and query a certain post  | at most 1.0s / post required |


Query content capabilities: 
* query the number of love of a post;
* query the number of comments;
* query the comments;
* query the average number of likes;
* query the average number of comments;