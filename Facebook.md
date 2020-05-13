**General endpoint:** `https://web-rfnl5hmkocvsi.azurewebsites.net/FBFINAL/REST.php`

# Using access tokens for facebook:

##Support for jwt. You can now send requests using jwt token instead of fbid. Example: "https://web-rfnl5hmkocvsi.azurewebsites.net/FBFINAL/REST.php?do=avgComms&jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjo0MDIyMn0.gkyKEq8EdNVTzP0gki8UtNZmZSN-ioF6lTOaMeTWZfM"

**Instead of using userId/fbid you can just pass a token like the example above^**

## 1. Login

Will get the access tokens and pages for user, will store it in the database and will return to the redirect.

**Method**: `GET`


**Parameters**:
1. userId - ID of the new registered user
2. jwt - token that replaces userId
3. redirect - url to redirect after saving tokens to database
4. do="login"

**Return:**
None

**Example:** `http://web-rfnl5hmkocvsi.azurewebsites.net/FBFINAL/REST.php?do=login&userId=69420&redirect=https%3A%2F%2Fwww.google.com%2F`

## 2. Get comments

Returns all the comments for a given post.

**Method**: `GET`


**Parameters**:
1. postId - the ID of the post, can be get by using getPosts
2. fbid - ID in our database of the user
3. jwt - token that replaces fbid
4. do="getComments"

**Example:** `http://web-rfnl5hmkocvsi.azurewebsites.net/FBFINAL/REST.php?do=getComments&postId=112510383726603_127510862226555&fbid=69420`

**Return:** JSON like:
```
{
    "COUNT": 1,
    "COMMENTS": [
        [
            "NUME",
            "MESAJ"
        ]
    ]
}
```


## 3. Get likes count

Returns the number of likes for a given post.

**Method**: `GET`


**Parameters**:
1. postId - the ID of the post, can be get by using getPosts
2. fbId - ID in our database of the user
3. jwt - token that replaces fbid
4. do="getLikeCount"

**Example:** `http://web-rfnl5hmkocvsi.azurewebsites.net/FBFINAL/REST.php?do=getLikeCount&postId=112510383726603_127510862226555&fbid=69420`

**Return:** JSON like:
```
{
    "COUNT": 1,
}
```

## 4. Get last 3 comments

Returns the last 3 comments from a given post.

**Method**: `GET`


**Parameters**:
1. postId - the ID of the post, can be get by using getPosts
2. fbid- ID in our database of the user
3. jwt - token that replaces fbid
4. do="last3comments"

**Example:** `https://web-rfnl5hmkocvsi.azurewebsites.net/FBFINAL/REST.php?do=last3comments&postId=112510383726603_119708059673502&fbid=69420`

**Return:** JSON like:
```
{
    "COUNT": 3,
    "COMMENTS": [
        [
            "NUME",
            "MESAJ"
        ],
        [
            "NUME",
            "MESAJ"
        ],
        [
            "NUME",
            "MESAJ"
        ]
    ]
}
```

## 5. Get pages

Returns a list of all pages monitored by user. Because facebook does not allow posting in users' accounts, we post in the page with the first ID here.

**Method**: `GET`

**Parameters**:
1. fbid - ID in our database of the user
2. jwt - token that replaces fbid
3. do="getPages"

**Example:** `http://web-rfnl5hmkocvsi.azurewebsites.net/FBFINAL/REST.php?do=getPages&fbid=69420`

**Return:** JSON like:
```
{
    "COUNT": 1,
    "PAGE_IDS": [
        112510383726603
    ]
}
```

## 6. Get Posts
Returns all posts IDs of the user on the first page (returned by getPages).

**Method**: `GET`

**Parameters**:
1. fbid - ID in our database of the user
2. jwt - token that replaces fbid
3. paginaId - the page that contains the requested informations, if not present will take the first available one.
4. do="getPostsArray"

**Example:** `http://web-rfnl5hmkocvsi.azurewebsites.net/FBFINAL/REST.php?do=getPostsArray&fbid=69420`

**Return:** JSON like:
```
{
    "COUNT": 1,
    "POST_IDS": [
        112510383726603_127510862226555
    ]
}
```

## 7. Get best post

Searches in all posts of the user on the first page (returned by getPages) and returns the ID of the post with the most likes

**Method**: `GET`

**Parameters**:
1. fbid - ID in our database of the user
2. jwt - token that replaces fbid
3. paginaId - the page that contains the requested informations, if not present will take the first available one.
4. do="getBestPost"

**Example:** `http://web-rfnl5hmkocvsi.azurewebsites.net/FBFINAL/REST.php?do=getBestPost&fbid=69420`

**Return:** JSON like:
```
{
    "COUNT": 1,
    "POST_IDS": [
        112510383726603_127510862226555
    ]
}
```

## 8. Post URL

Post a message and attaches a url. (adds a thumbnail of the website in URL)

**Method**: `GET`

**Parameters**:
1. fbid - ID in our database of the user
2. jwt - token that replaces fbid
3. url - the url to be attached
4. message - the message of the post
5. paginaId - the page we will post on, if not present will take the first available one.
6. do="PostUrl"

**Example:** `http://web-rfnl5hmkocvsi.azurewebsites.net/FBFINAL/REST.php?do=PostUrl&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DtHi-JeRSEMo&mesaj=This+sounds+a+lot+like+I%27m+blue&fbid=69420&submit=Url`

**Return:** JSON like:
```
{
    "MESSAGE": "Success",
    "POST_ID": "112510383726603_127510862226555"
}
```

## 9. Post image

Post text and attaches an image from a given url

**Method**: `GET`

**Parameters**:
1. fbid - ID in our database of the user
2. jwt - token that replaces fbid
3. image - the url of the photo
4. message - the message of the post
5. paginaId - the page we will post on, if not present will take the first available one.
6. do="PostImage"

**Example:** `https://web-rfnl5hmkocvsi.azurewebsites.net/FBFINAL/REST.php?do=PostImage&image=https%3A%2F%2Fmedia.geeksforgeeks.org%2Fwp-content%2Fuploads%2Fgeeksforgeeks-6-1.png&mesaj=test+test+test+test&fbid=69420&submit=Image`

**Return:** JSON like:
```
{
    "MESSAGE": "Success",
    "POST_ID": "112510383726603_127510862226555"
}
```

## 10. Post message

Posts text


**Method**: `GET`

**Parameters**:
1. fbid - ID in our database of the user
2. jwt - token that replaces fbid
3. messenger - the message of the post
4. paginaId - the page we will post on, if not present will take the first available one.
4. do="PostMessage"

**Example:** `http://web-rfnl5hmkocvsi.azurewebsites.net/FBFINAL/REST.php?do=PostMessage&messenger=Proba+1%2C+2%2C+3%2C+4%2C+5%2C+6&fbid=69420&submit=Message`

**Return:** JSON like:
```
{
    "MESSAGE": "Success",
    "POST_ID": "112510383726603_127510862226555"
}
```

## 11. Get post text

Returns the text in a given post

**Method**: `GET`


**Parameters**:
1. postId - the ID of the post, can be get by using getPosts
2. jwt - token that replaces fbid
3. fbId - ID in our database of the user
4. do="getText"

**Example:** `http://web-rfnl5hmkocvsi.azurewebsites.net/FBFINAL/REST.php?do=getText&postId=112510383726603_127510862226555&fbid=69420`

**Return:** JSON like:
```
{
    "MESSAGE": "Aceasta nu este o parola a mea, in caz ca va intrebati"
}
```

## 12. Get User Name
Returns the name of a given user

**Method**: `GET`


**Parameters**:
1. fbId - ID in our database of the user
2. jwt - token that replaces fbid
3. do="getUserName"

**Example:** `https://web-rfnl5hmkocvsi.azurewebsites.net/FBFINAL/REST.php?do=getUserName&fbid=69420`

**Return:** JSON like:
```
{
    "NAME":"Acesta nu este numele meu, in caz ca va intrebati"
}
```
## 13. Get Page Name
Returns the name of a given page (that belongs to user)

**Method**: `GET`


**Parameters**:
1. fbId - ID in our database of the user (who has the page)
2. jwt - token that replaces fbid
3. paginaID - the page that you want to find the name of, if not present will take the first available one.
4. do="getPageName"

**Example:** `https://web-rfnl5hmkocvsi.azurewebsites.net/FBFINAL/REST.php?do=getPageName&fbid=69420&paginaId=106690707715903`
**Return:** JSON like:
```
{
    "NAME":"Proiect IP"
}
```

## 14. Get Avarage Likes
Returns the avarage likes of a given page (that belongs to user) for the last 25 posts.

**Method**: `GET`


**Parameters**:
1. fbId - ID in our database of the user (who has the page)
2. jwt - token that replaces fbid
3. do="avgLikes"

**Example:** `https://web-rfnl5hmkocvsi.azurewebsites.net/FBFINAL/REST.php?do=avgLikes&fbid=40222`

**Return:** JSON like:
```
{
    "LIKEAVG":0.12
}
```


## 14. Get Avarage Comments
Returns the avarage comments of a given page (that belongs to user) for the last 25 posts.

**Method**: `GET`


**Parameters**:
1. fbId - ID in our database of the user (who has the page)
2. jwt - token that replaces fbid
3. paginaId - the page that contains the requested informations, if not present will take the first available one.
4. do="avgComms"

**Example:** `https://web-rfnl5hmkocvsi.azurewebsites.net/FBFINAL/REST.php?do=avgComms&fbid=40222`

**Return:** JSON like:
```
{
    "AVGCOMMS":0.32
}
```

## 15. Get Avarage Shares
Returns the avarage shares of a given page (that belongs to user) for the last 25 posts.

**Method**: `GET`


**Parameters**:
1. fbId - ID in our database of the user (who has the page)
2. jwt - token that replaces fbid
3. paginaId - the page that contains the requested informations, if not present will take the first available one.
4. do="avgShares"

**Example:** `https://web-rfnl5hmkocvsi.azurewebsites.net/FBFINAL/REST.php?do=avgShares&fbid=40222`

**Return:** JSON like:
```
{
    "AVGSHARES":0.2
}
```

## 14. Get Average Likes in interval
Returns the average likes of a given page (that belongs to user) in the interval.

**Method**: `GET`


**Parameters**:
1. fbId - ID in our database of the user (who has the page)
2. jwt - token that replaces fbid
3. begin - unix timestamp for interval beginning
4. end - unix timestamp for interval ending
5. paginaId - the page that contains the requested informations, if not present will take the first available one.
6. do="avgLikesTime"

**Example:** `https://web-rfnl5hmkocvsi.azurewebsites.net/FBFINAL/REST.php?do=avgLikesTime&jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjo0MDIyMn0.gkyKEq8EdNVTzP0gki8UtNZmZSN-ioF6lTOaMeTWZfM&begin=1&end=1589209508`

**Return:** JSON like:
```
{
    "LIKEAVG":0.12
}
```


## 14. Get Average Comments in interval
Returns the average comments of a given page (that belongs to user) in the given interval.

**Method**: `GET`


**Parameters**:
1. fbId - ID in our database of the user (who has the page)
2. jwt - token that replaces fbid
3. begin - unix timestamp for interval beginning
4. end - unix timestamp for interval ending
5. paginaId - the page that contains the requested informations, if not present will take the first available one.
6. do="avgCommsTime"

**Example:** `https://web-rfnl5hmkocvsi.azurewebsites.net/FBFINAL/REST.php?do=avgCommsTime&jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjo0MDIyMn0.gkyKEq8EdNVTzP0gki8UtNZmZSN-ioF6lTOaMeTWZfM&begin=1&end=1589209508`

**Return:** JSON like:
```
{
    "AVGCOMMS":0.32
}
```

## 15. Get Average Shares in interval
Returns the average shares of a given page (that belongs to user) in the given interval.

**Method**: `GET`


**Parameters**:
1. jwt - you know...
2. do="avgSharesTime"
3. begin - unix timestamp for interval beginning
4. end - unix timestamp for interval ending
5. paginaId - the page that contains the requested informations, if not present will take the first available one.
6. do="avgSharesTime"

**Example:** `https://web-rfnl5hmkocvsi.azurewebsites.net/FBFINAL/REST.php?do=avgSharesTime&jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjo0MDIyMn0.gkyKEq8EdNVTzP0gki8UtNZmZSN-ioF6lTOaMeTWZfM&begin=1&end=1589209508`

**Return:** JSON like:
```
{
    "AVGSHARES":0.2
}
```

## 16. Get number of shares
Returns the number of shares of a certain post

**Method**: `GET`


**Parameters**:
1. fbid - ID in our database of the user (who has the page)
2. jwt - token that replaces fbid
3. postId - the ID of the post you want to discover the number of shares
4. do="getNumberShares"


**Example:** `https://web-rfnl5hmkocvsi.azurewebsites.net/FBFINAL/REST.php?do=getNumberShares&postId=112510383726603_133321141645527&fbid=69420`

**Return:** JSON like:
```
{
    "COUNT":2
}
```

## 17. Get the most shared post
Returns the post that has the most shares

**Method**: `GET`


**Parameters**:
1. fbid- ID in our database of the user (who has the page)
2. jwt - token that replaces fbid
3. paginaId - the page that contains the requested informations, if not present will take the first available one.
4. do="MostShared"


**Example:** `http://web-rfnl5hmkocvsi.azurewebsites.net/FBFINAL/REST.php?do=MostShared&fbid=69420`

**Return:** JSON like:

In case the account doesn't have posts with shares:

```
{
    "mostShared": 0
}
```

In case the account has posts with shares:

```
{
    "mostShared": "112510383726603_133321141645527"
}
```

## 18. The most encountered hashtag in user posts
Returns the most encountered hashtag in user posts

**Method**: `GET`


**Parameters**:
1. fbid - ID in our database of the user (who has the page)
2. jwt - token that replaces fbid
3. paginaId - the page that contains the requested informations, if not present will take the first available one.
4. do="NumberOfHashTags"


**Example:** `https://web-rfnl5hmkocvsi.azurewebsites.net/FBFINAL/REST.php?do=NumberOfHashTags&fbid=69420`

**Return:** JSON like:
```
{
    "popularHashTag":"#camioane3"
}
```

## 19. Multiple photo-post

Posts multiple photos at once, creating a short album

**Method**: `GET`


**Parameters**:
1. fbid - ID in our database of the user (who has the page)
2. jwt - token that replaces fbid
3. image - url-urile imaginilor separate prin '+'
4. paginaId - the page that contains the requested informations, if not present will take the first available one.
5. do="MultipleImage"



**Example:** `https://web-rfnl5hmkocvsi.azurewebsites.net/FBFINAL/REST.php?do=MultipleImage&image=https%3A%2F%2Fwww.ecopetit.cat%2Fwpic%2Fmpic%2F20-200585_blue-eyes-hd.jpg%2Bhttps%3A%2F%2Fwww.imgbase.info%2Fimages%2Fsafe-wallpapers%2Fdigital_art%2Fphoto_manipulation%2F29255_photo_manipulation_colorful_eye.jpg&mesaj=gagasfa&fbid=69420&paginaId=112510383726603&submit=MultipleImage`

**Return:** JSON like:
```
{"MESSAGE":"Success","POST_ID":"112510383726603_137312947913013"}
```


# Error handling

In case any of the previous APIs fail, an JSON with the following format will be received
```
{
    "MESSAGE": "Failure",
    "ERROR": <Error message>
}
```