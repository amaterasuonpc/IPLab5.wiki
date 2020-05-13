Hello world!

**General endpoint:** `https://web-rfnl5hmkocvsi.azurewebsites.net/DPZ/REST.php`

**!!Regarding Tokens**->If you send an invalid token you will receive HTTP ERROR 500//The page will stop working

## 1. Login

Will get the access tokens and pages for user, will store it in the database and will return to the redirect.

**Method**: `GET`


**Parameters**:
1. userId - ID of the new registered user !Atentie la case
2. token - JWTtype token that contains an user_id. ! se poate folosi userId sau token dar nu impreuna
3. redirect - url to redirect after saving tokens to database
4. do="login"

**Return:**
None

**Example:** `https://web-rfnl5hmkocvsi.azurewebsites.net/DPZ/REST.php?do=login&userId=6942069&redirect=https%3A%2F%2Fwww.google.com%2F`

## 2. Get Posts
Returns IDs of all user's posts

**Method**: `GET`

**Parameters**:
1. userid - ID in our database of the user
2. token - JWT-type token that contains an user_id. ! se poate folosi userid sau token dar nu impreuna
3. do="getPhotosArray"

**Example:** `https://web-rfnl5hmkocvsi.azurewebsites.net/DPZ/REST.php?do=getPhotosArray&userid=69420`

**Return:** JSON like:
```
{
    "COUNT": 1,
    "POST_IDS": [
        112510383726603_127510862226555
    ]
}
```

## 3. Get best post
Searches in all posts of the user and returns the ID of the post with the most faves

**Method**: `GET`

**Parameters**:
1. userid - ID in our database of the user
2. token - JWT-type token that contains an user_id.! se poate folosi userid sau token dar nu impreuna
3. do="getBestPost"

**Example:** `https://web-rfnl5hmkocvsi.azurewebsites.net/DPZ/REST.php?do=getBestPost&userid=69420`

**Return:** JSON like:
```
{
    "POST_ID":"49773772083",
    "FAVES":"3"
}
```

## 4. Get username
Returns the username of the userid

**Method**: `GET`

**Parameters**:
1. userid - ID in our database of the user
2. token - JWT-type token that contains an user_id.! se poate folosi userid sau token dar nu impreuna
3. do="getAccountName"

**Example:** `https://web-rfnl5hmkocvsi.azurewebsites.net/DPZ/REST.php?do=getAccountName&userid=69420`

**Return:** JSON like:
```
{
    "FULLNAME": "Stefan Dobrica",
}
```

## 5. Get comments

Returns all the comments for a given post.

**Method**: `GET`


**Parameters**:
1. postId - the ID of the post, can be get by using getPosts
2. userid - ID in our database of the user
3. token - JWT-type token that contains an user_id.! se poate folosi userid sau token dar nu impreuna
4. do="getComments"

**Example:** `https://web-rfnl5hmkocvsi.azurewebsites.net/DPZ/REST.php?do=getComments&postId=49765475798&userid=69420`

**Return:** JSON like:
```
{
    "COUNT": 2,
    "COMMENTS": [
        {
            "AUTHOR":"Stefan Stafie,
            "AUTHORID":"188229055@N08"
            "COMMENT":"S-au facut frunzele verzi"
        },
        {
            "AUTHOR":"Stefan Dobrica"
            "AUTHORID":"187819401@N07"
            "COMMENT":"nici nu mai am ce sa spun, domnul Stafie le-a spus pe toate deja"
        }
    ]
}
```

## 6. Get faves count
Returns the number of faves for a given post.

**Method**: `GET`


**Parameters**:
1. postId - the ID of the post, can be get by using getPosts
2. userid - ID in our database of the user
3. token - JWT-type token that contains an user_id.! se poate folosi userid sau token dar nu impreuna
4. do="getFaveCount"

**Example:** `https://web-rfnl5hmkocvsi.azurewebsites.net/DPZ/REST.php?do=getFaveCount&postId=49765475798&userid=69420`

**Return:** JSON like:
```
{
    "FAVECOUNT": 3
}
```

## 7. Get last 3 comments

Returns the last 3 comments from a given post.

**Method**: `GET`


**Parameters**:
1. postId - the ID of the post, can be get by using getPosts
2. userid - ID in our database of the user
3. token - JWT-type token that contains an user_id.! se poate folosi userid sau token dar nu impreuna
4. do="last3comments"

**Example:** `https://web-rfnl5hmkocvsi.azurewebsites.net/DPZ/REST.php?do=last3comments&postId=49765475798&userid=69420`

**Return:** JSON like:
```
[
{"AUTHOR":"Catalin Stefanica","AUTHORID":"187936600@N06","COMMENT":"Cred ca am intarziat"},
{"AUTHOR":"Stefan Dobrica","AUTHORID":"187819401@N07","COMMENT":"nici nu mai am ce sa spun, domnul Stafie le-a spus pe toate deja"},
{"AUTHOR":"Stefan Dobrica","AUTHORID":"187819401@N07","COMMENT":"[https:\/\/www.flickr.com\/photos\/188229055@N08] cat adevar, domnule Stafie, cat adevar."}
]

```

## 8. Post image

Post text and attaches an image from a given url

**Method**: `GET`

**Parameters**:
1. userid - ID in our database of the user
2. token - JWT-type token that contains an user_id.! se poate folosi userid sau token dar nu impreuna
3. image - the url of the photo
4. message - the message of the post
5. do="PostImage"

**Example:** `https://web-rfnl5hmkocvsi.azurewebsites.net/DPZ/REST.php?do=PostImage&image=https%3A%2F%2Fi.imgur.com%2FWqIK04l.jpg&token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjoxMTksImlhdCI6MTU4OTI5NjM3NS41MTczMTZ9.4PBt1dslIP2elh_Bg0S9EglipbJ0ulUvYdtuMZql1d8&message=blabla2&userid=8453&submit=PostImage`

**Return:** JSON like:
```
{
    "MESSAGE": "Success",
    "POST_ID": "112510383726603_127510862226555"
}
```
## 8.1 Post multiple images

Post text and attaches an image from a given url

**Method**: `GET`

**Parameters**:
1. userid - ID in our database of the user
2. token - JWT-type token that contains an user_id.! se poate folosi userid sau token dar nu impreuna
3. image - the urls of the photos separated by commas
4. message - the message of the posts
5. do="PostImage"

**Example:** `https://web-rfnl5hmkocvsi.azurewebsites.net/DPZ/REST.php?do=PostImage&image=https%3A%2F%2Fi.imgur.com%2FWqIK04l.jpg,https%3A%2F%2Fi.imgur.com%2FWqIK04l.jpg&token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjoxMTksImlhdCI6MTU4OTI5NjM3NS41MTczMTZ9.4PBt1dslIP2elh_Bg0S9EglipbJ0ulUvYdtuMZql1d8&message=blabla2&userid=8453&submit=PostImage`

**Return:** JSON like:
```
{
    "MESSAGE": "Success",
    "POST_ID0":"49886944776"
    "POST_ID1":"49886944916"

}

On failure:
{
     "MESSAGE":"FAILURE",
     "ERROR":"BAD URL 0"
}
The first bad url is mentioned and the posting will stop.
```
## 9. The most encountered tag in user's posts.
Returns the number of faves for a given post.

**Method**: `GET`


**Parameters**:
1. userid - ID in our database of the user
2. token - JWT-type token that contains an user_id.! se poate folosi userid sau token dar nu impreuna
3. do="getMostCommonTag"

**Example:** `https://web-rfnl5hmkocvsi.azurewebsites.net/DPZ/REST.php?do=getMostCommonTag&token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjo3NCwiaWF0IjoxNTg5MjM4NTY2LjMxNDMyNH0.ojjVzUcZdS6iaR8qlOkNnNovznx2C8C7DoYmU3dzU3s`

**Return:** JSON like:
```
{"MOSTCOMMONTAG":"DPZFlickr","APPEARANCES":4}
```

## 9. The average number of faves
Returns the average number of faves that an user gained, also the total faves a user has received.

**Method**: `GET`


**Parameters**:
1. userid - ID in our database of the user
2. token - JWT-type token that contains an user_id.! se poate folosi userid sau token dar nu impreuna
3. do="getAverageFaves"

**Example:** `https://web-rfnl5hmkocvsi.azurewebsites.net/DPZ/REST.php?do=getAverageFaves&token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjo3NCwiaWF0IjoxNTg5MjM4NTY2LjMxNDMyNH0.ojjVzUcZdS6iaR8qlOkNnNovznx2C8C7DoYmU3dzU3s`

**Return:** JSON like:
```
{"AVERAGEFAVES":1.4,"TOTAL":7}
```

## 10. The average number of comments
Returns the average number of comments that an user has gained, also the total comments a user has received.

**Method**: `GET`


**Parameters**:
1. userid - ID in our database of the user
2. token - JWT-type token that contains an user_id.! se poate folosi userid sau token dar nu impreuna
3. do="getAverageComments"

**Example:** `https://web-rfnl5hmkocvsi.azurewebsites.net/DPZ/REST.php?do=getAverageComments&token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjo3NCwiaWF0IjoxNTg5MjM4NTY2LjMxNDMyNH0.ojjVzUcZdS6iaR8qlOkNnNovznx2C8C7DoYmU3dzU3s`

**Return:** JSON like:
```
{"AVERAGECOMMENTS":0.8,"TOTAL":4}
```


## 11. The average number of faves in given time-interval
Returns the average number of faves that an user gained, also the total faves a user has received in given time-interval

**Method**: `GET`


**Parameters**:
1. userid - ID in our database of the user
2. token - JWT-type token that contains an user_id.! se poate folosi userid sau token dar nu impreuna
3. timestamp1 - begin time interval
4. timestamp2 - end time interval
5. do="getAverageFavesBetween"

**Example:** `https://web-rfnl5hmkocvsi.azurewebsites.net/DPZ/REST.php?do=getAverageFavesBetween&userid=8453&timestamp1=1548979200&timestamp2=1589407205`

**Return:** JSON like:
```
{"AVERAGEFAVES":0.5,"TOTAL":5}
```

## 12. The average number of comments in given time-interval
Returns the average number of comments that an user has gained, also the total comments a user has received in given interval.

**Method**: `GET`


**Parameters**:
1. userid - ID in our database of the user
2. token - JWT-type token that contains an user_id.! se poate folosi userid sau token dar nu impreuna
3. timestamp1 - begin time interval
4. timestamp2 - end time interval
5. do="getAverageCommentsBetween"

**Example:** `https://web-rfnl5hmkocvsi.azurewebsites.net/DPZ/REST.php?do=getAverageCommentsBetween&userid=8453&timestamp1=1548979200&timestamp2=1589407205`

**Return:** JSON like:
```
{"AVERAGEFAVES":0.5,"TOTAL":5}
```


# Error handling

There shall be no errors. But if there are, they are returned in a JSON like:
```
{
    "MESSAGE": "Failure",
    "ERROR": <Error message>
}
```
