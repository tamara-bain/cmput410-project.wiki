# API Documentation for Hindlebook

If any errors, inconsistencies, or problems are encountered when attempting to interface with our API, please contact mark.galloway@ualberta.ca directly.

## Limitations:   
* ~~Currently, no authentication (Subject to change)~~  
* Currently, api urls are prefixed with "api/"  (Subject to change) 
* ~~We are currently using 'content_type' instead of 'content-type' (May not change...)~~   
* ~~We do not support the updating of comments, due to permissions... (May not change...)~~
* We only support the complete updating to the comments of a post. For example, if your post update includes "comments":[], this will clear all original comments from the post. If you do not want this behaviour, do not include "comments"
* We support partial updates to Posts, with the exception of Authors. The author of a Post cannot be changed.     
* We are currently not providing the "url" field.  

## Authentication:
HTTP Basic Auth.    
**Authentication: 'host:password'** format. Please contact me directly for this.   
Additionally, we require information for the authenticated user that you are vouching for. This will come in the form of an additional header.   
**Username: {username}:{uuid}**   

How do you add these to curl? Like so:   
curl -u host:password -H "Username: Mark:152c5ee9-976f-48e5-934c-9ee163582d78"  http://some/service/url   


## Method 1: Get all visible posts  
URL: http://hindlebook.tamarabyte.com/api/author/posts   
Requirement: get posts that are visible to the currently authenticated user  
Methods [ GET ]   

####Request example:  
    GET /api/author/posts HTTP/1.1  
    Host: hindlebook.tamarabyte.com:80   
    Content-Type: application/json
    Username: username:uuid   

####Response example:     
    {   
      "posts": [ {    
          "title": "Ugh, I hate thinking up titles.",   
          "source": "http://hindlebook.tamarabyte.com",   
          "origin": "http://hindlebook.tamarabyte.com",   
          "description": "A Post. What else would it be?",  
          "content-type": "text/html",   
          "content": "Does anyone even use this server?",   
          "categories": ["#selfie"],   
          "comments": [ {
              "author": {
                   "displayname": "Mark",
                   "host": "http://hindlebook.tamarabyte.com",
                   "id":"152c5ee9-976f-48e5-934c-9ee163582d78"
               },
               "comment":"Sadly",
               "pubDate": "2015-03-12T02:57:38.215799Z",
               "guid": "5471fe89-7697-4625-a06e-b3ad18577b72"
            }
          ]    
          "pubDate": "2015-03-12T02:54:38.215799Z",   
          "guid": "6a6cffd3-c388-431d-ace9-f4e5bcb3cb87",   
          "visibility": "PUBLIC",   
          "author": {
              "displayname": "Tamara",
              "host": ""http://hindlebook.tamarabyte.com"",
              "id": "152c5ee9-976f-48e5-934c-9ee163582d79"
              "url": "http://hindlebook.tamarabyte.com/api/author/152c5ee9-976f-48e5-934c-9ee163582d79"
          }   
        } 
      ] 
    }    



## Method 2: Get all public posts
URL: http://hindlebook.tamarabyte.com/api/posts   
Requirement: get all posts marked as public on the server   
Methods [ GET ]   

####Request example:  
    GET /api/posts/ HTTP/1.1  
    Host: hindlebook.tamarabyte.com:80   
    Content-Type: application/json  

####Response example:     
    {   
      "posts": [ {    
          "title": "Ugh, I hate thinking up titles.",   
          "source": "http://hindlebook.tamarabyte.com",   
          "origin": "http://hindlebook.tamarabyte.com",   
          "description": "A Post. What else would it be?",  
          "content-type": "text/html",   
          "content": "Does anyone even use this server?",   
          "categories": ["#selfie"],   
          "comments": [ {
              "author": {
                   "displayname": "Mark",
                   "host": "http://hindlebook.tamarabyte.com",
                   "id":"152c5ee9-976f-48e5-934c-9ee163582d78"
               },
               "comment":"Sadly",
               "pubDate": "2015-03-12T02:57:38.215799Z",
               "guid": "5471fe89-7697-4625-a06e-b3ad18577b72"
            }
          ]    
          "pubDate": "2015-03-12T02:54:38.215799Z",   
          "guid": "6a6cffd3-c388-431d-ace9-f4e5bcb3cb87",   
          "visibility": "PUBLIC",   
          "author": {
              "displayname": "Tamara",
              "host": ""http://hindlebook.tamarabyte.com"",
              "id": "152c5ee9-976f-48e5-934c-9ee163582d79"
              "url": "http://hindlebook.tamarabyte.com/api/author/152c5ee9-976f-48e5-934c-9ee163582d79"
          }   
        } 
      ] 
    }    


## Method 3: Get all visible posts made by an author
URL: http://hindlebook.tamarabyte.com/api/author/{AUTHOR_ID}/posts  
Requirement: get all posts made by {AUTHOR_ID} visible to the currently authenticated user  
Methods [ GET ]   

####Request example:  
    GET /api/author/152c5ee9-976f-48e5-934c-9ee163582d79/posts HTTP/1.1  
    Host: hindlebook.tamarabyte.com:80   
    Content-Type: application/json  
    Username: username:uuid   

####Response example:     
    {   
      "posts": [ {    
          "title": "Ugh, I hate thinking up titles.",   
          "source": "http://hindlebook.tamarabyte.com",   
          "origin": "http://hindlebook.tamarabyte.com",   
          "description": "A Post. What else would it be?",  
          "content-type": "text/html",   
          "content": "Does anyone even use this server?",   
          "categories": ["#selfie"],   
          "comments": [ {
              "author": {
                   "displayname": "Mark",
                   "host": "http://hindlebook.tamarabyte.com",
                   "id":"152c5ee9-976f-48e5-934c-9ee163582d78"
               },
               "comment":"Sadly",
               "pubDate": "2015-03-12T02:57:38.215799Z",
               "guid": "5471fe89-7697-4625-a06e-b3ad18577b72"
            }
          ]    
          "pubDate": "2015-03-12T02:54:38.215799Z",   
          "guid": "6a6cffd3-c388-431d-ace9-f4e5bcb3cb87",   
          "visibility": "PUBLIC",   
          "author": {
              "displayname": "Tamara",
              "host": ""http://hindlebook.tamarabyte.com"",
              "id": "152c5ee9-976f-48e5-934c-9ee163582d79"
              "url": "http://hindlebook.tamarabyte.com/api/author/152c5ee9-976f-48e5-934c-9ee163582d79"
          }   
        } 
      ] 
    }    


## Method 4: Access to a post
URL: http://hindlebook.tamarabyte.com/api/post/{POST_ID}  
Requirement: get access to a single post with id = {POST_ID}     
Methods [ GET, POST, PUT ], where POST=INSERT and PUT=UPDATE/INSERT

####Request example:  
    POST /api/post/6a6cffd3-c388-431d-ace9-f4e5bcb3cb87 HTTP/1.1  
    Host: hindlebook.tamarabyte.com:80   
    Content-Type: application/json  
    Username: username:uuid   

####Response example:     
    {   
      "posts": [ {    
          "title": "Ugh, I hate thinking up titles.",   
          "source": "http://hindlebook.tamarabyte.com",   
          "origin": "http://hindlebook.tamarabyte.com",   
          "description": "A Post. What else would it be?",  
          "content-type": "text/html",   
          "content": "Does anyone even use this server?",   
          "categories": ["#selfie"],   
          "comments": [ {
              "author": {
                   "displayname": "Mark",
                   "host": "http://hindlebook.tamarabyte.com",
                   "id":"152c5ee9-976f-48e5-934c-9ee163582d78"
               },
               "comment":"Sadly",
               "pubDate": "2015-03-12T02:57:38.215799Z",
               "guid": "5471fe89-7697-4625-a06e-b3ad18577b72"
            }
          ]    
          "pubDate": "2015-03-12T02:54:38.215799Z",   
          "guid": "6a6cffd3-c388-431d-ace9-f4e5bcb3cb87",   
          "visibility": "PUBLIC",   
          "author": {
              "displayname": "Tamara",
              "host": ""http://hindlebook.tamarabyte.com"",
              "id": "152c5ee9-976f-48e5-934c-9ee163582d79"
              "url": "http://hindlebook.tamarabyte.com/api/author/152c5ee9-976f-48e5-934c-9ee163582d79"
          }   
        } 
      ] 
    }    


####Request example:  
    PUT /api/post/6a6cffd3-c388-431d-ace9-f4e5bcb3cb87 HTTP/1.1  
    Host: hindlebook.tamarabyte.com:80   
    Content-Type: application/json  
    Username: username:uuid

    {      
      "title": "Ugh, I hate thinking up titles.",   
      "source": "http://hindlebook.tamarabyte.com",   
      "origin": "http://hindlebook.tamarabyte.com",   
      "description": "A Post. What else would it be?",  
      "content-type": "text/html",   
      "content": "Does anyone even use this server? EDIT: I guess so.",   
      "categories": ["#selfie"],   
      "comments": [ {
          "author": {
               "displayname": "Mark",
               "host": "http://hindlebook.tamarabyte.com",
               "id":"152c5ee9-976f-48e5-934c-9ee163582d78"
          },
          "comment":"Sadly",
          "pubDate": "2015-03-12T02:57:38.215799Z",
          "guid": "5471fe89-7697-4625-a06e-b3ad18577b72"
      }]    
      "pubDate": "2015-03-12T02:54:38.215799Z",   
      "guid": "6a6cffd3-c388-431d-ace9-f4e5bcb3cb87",   
      "visibility": "PUBLIC",   
      "author": {
          "displayname": "Tamara",
          "host": ""http://hindlebook.tamarabyte.com"",
          "id": "152c5ee9-976f-48e5-934c-9ee163582d79"
          "url": "http://hindlebook.tamarabyte.com/api/author/152c5ee9-976f-48e5-934c-9ee163582d79"
       }   
      } 
     ] 
    } 

####Response example:     
    {   
      "posts": [ {    
          "title": "Ugh, I hate thinking up titles.",   
          "source": "http://hindlebook.tamarabyte.com",   
          "origin": "http://hindlebook.tamarabyte.com",   
          "description": "A Post. What else would it be?",  
          "content-type": "text/html",   
          "content": "Does anyone even use this server? EDIT: I guess so.",   
          "categories": ["#selfie"],   
          "comments": [ {
              "author": {
                   "displayname": "Mark",
                   "host": "http://hindlebook.tamarabyte.com",
                   "id":"152c5ee9-976f-48e5-934c-9ee163582d78"
               },
               "comment":"Sadly",
               "pubDate": "2015-03-12T02:57:38.215799Z",
               "guid": "5471fe89-7697-4625-a06e-b3ad18577b72"
            }
          ]    
          "pubDate": "2015-03-12T02:54:38.215799Z",   
          "guid": "6a6cffd3-c388-431d-ace9-f4e5bcb3cb87",   
          "visibility": "PUBLIC",   
          "author": {
              "displayname": "Tamara",
              "host": ""http://hindlebook.tamarabyte.com"",
              "id": "152c5ee9-976f-48e5-934c-9ee163582d79"
              "url": "http://hindlebook.tamarabyte.com/api/author/152c5ee9-976f-48e5-934c-9ee163582d79"
          }   
        } 
      ] 
    }    



## Method 5: Author to Author Friendship querying    
URL: http://hindlebook.tamarabyte.com/api/friends/{AUTHOR_ID}/{AUTHOR_ID}    
Requirement: Find out if two authors are friends   
Methods [ GET ]   

####Request example:  
    GET /api/friends/cce8a55c-a3ee-4fb6-933e-2b13463844a4/e4a522a9-9084-4a3d-82bb-77c74c75b969 HTTP/1.1  
    Host: hindlebook.tamarabyte.com:80   
    Content-Type: application/json  
    Username: username:uuid   

####Response example:     
    {
      "query": "friends",
      "friends": "YES",
      "authors": [
        "cce8a55c-a3ee-4fb6-933e-2b13463844a4",
        "e4a522a9-9084-4a3d-82bb-77c74c75b969"
      ]
    }


## Method 6: Bulk Author Friendship querying    
URL: http://hindlebook.tamarabyte.com/api/friends/{AUTHOR_ID}   
Requirement: Find out if an author is friends with a number of other Authors   
Methods [ POST ]   

####Request example:  
    POST /api/friends/cce8a55c-a3ee-4fb6-933e-2b13463844a4 HTTP/1.1  
    Host: hindlebook.tamarabyte.com:80   
    Content-Type: application/json  

    {
      "query": "friends",
      "author": "cce8a55c-a3ee-4fb6-933e-2b13463844a4",
      "authors": [
        "e4a522a9-9084-4a3d-82bb-77c74c75b969",
        "85acb812-5380-4971-8c1d-845cfe1b4539",
        "b757ce39-960b-4702-baf8-3ad4ed29bcdb"
      ]
    }

####Response example:     
    {
      "query": "friends",
      "friends": [
        "e4a522a9-9084-4a3d-82bb-77c74c75b969"
      ],
      "author": "cce8a55c-a3ee-4fb6-933e-2b13463844a4"
    }



## Method 7: Friend Requesting
URL: http://hindlebook.tamarabyte.com/api/friendrequest   
Requirement: Make friend requests via API call
Methods [ POST ]   

####Request example:  
    POST /api/friendrequest HTTP/1.1  
    Host: hindlebook.tamarabyte.com:80   
    Content-Type: application/json  
    Username: username:uuid   

    {
      "query": "friendrequest",
      "author": {
          "id": "debc6a23-84b3-4749-bd30-0fc8c1f70012",
          "host": "http://hindlebook.tamarabyte.com",
          "displayname": "Tamara"
      },
      "friend": {
          "id": "c9024ae6-763b-43be-ab77-6d968fac5288",
          "host":"http://hindlebook.tamarabyte.com",
          "displayname":"Mark",
          "url":"http://hindlebook.tamarabyte.com/author/152c5ee9-976f-48e5-934c-9ee163582d78"
      }
    }

####Response example:     
    200 OK           - if both exist
    404 NOT FOUND    - one of the friends do not exist
    400 BAD REQUEST  - Malformed request