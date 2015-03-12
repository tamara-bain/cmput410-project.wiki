# API Documentation for Team 9  

## Limitations:   
* Currently, no authentication (Subject to change)  
* Currently, api urls are prefixed with "api/"  (Subject to change) 
* We are currently using 'content_type' instead of 'content-type' (May not change...)   
* We do not support the updating of comments, due to permissions... (May not change...)  

## Method 1: Get all visible posts  
URL: http://hindlebook.tamarabyte.com/api/author/posts   
Requirement: get posts that are visible to the currently authenticated user  
Methods [ GET ]   

####Request example:  
    PUT /api/author/posts HTTP/1.1  
    Host: hindlebook.tamarabyte.com:80   
    Content-Type: application/json  

####Response example:     
    {   
      "posts": [ {    
          "title": "Ugh, I hate thinking up titles.",   
          "source": "http://hindlebook.tamarabyte.com",   
          "origin": "http://hindlebook.tamarabyte.com",   
          "description": "A Post. What else would it be?",  
          "content_type": "text/html",   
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
URL: http://hindlebook.tamarabyte.com/posts   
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
          "content_type": "text/html",   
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

####Response example:     
    {   
      "posts": [ {    
          "title": "Ugh, I hate thinking up titles.",   
          "source": "http://hindlebook.tamarabyte.com",   
          "origin": "http://hindlebook.tamarabyte.com",   
          "description": "A Post. What else would it be?",  
          "content_type": "text/html",   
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
Methods [ GET, POST, PUT ]   

####Request example:  
    POST /api/post/6a6cffd3-c388-431d-ace9-f4e5bcb3cb87 HTTP/1.1  
    Host: hindlebook.tamarabyte.com:80   
    Content-Type: application/json  

####Response example:     
    {   
      "posts": [ {    
          "title": "Ugh, I hate thinking up titles.",   
          "source": "http://hindlebook.tamarabyte.com",   
          "origin": "http://hindlebook.tamarabyte.com",   
          "description": "A Post. What else would it be?",  
          "content_type": "text/html",   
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

    {      
      "title": "Ugh, I hate thinking up titles.",   
      "source": "http://hindlebook.tamarabyte.com",   
      "origin": "http://hindlebook.tamarabyte.com",   
      "description": "A Post. What else would it be?",  
      "content_type": "text/html",   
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
          "content_type": "text/html",   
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
