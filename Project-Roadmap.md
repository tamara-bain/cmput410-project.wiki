## Modules  
- [Login Module](#login)  
- [Feed Module](#feed)  
- [User Module](#user)  
- [Friends Module](#friends)  
- [Image Module](#image) 
- [Permissions Module](#perms)   
- [Search Module](#search)  
- [Connect Module](#connect)  

<a href="#login"></a>
###Login Module  
**Views:** login view, register view  
**Templates:** login template, registration template  
**Forms:** login form, registration form  
**Models:**  user model, server model  
**Admin:** users 

**User Stories:**  
* As an author, I want a consistent identity per server  
* As a server admin, I want to host multiple authors on my server  
* As a server admin, I want to be able allow users to sign up but require my OK to finally be on my server  
* As a server admin, I want to be able add, modify, and remove authors.   

![Login Mockup](https://github.com/Tamarabyte/cmput410-project/blob/master/Mockups/login.png?raw=true)  

<a href="#feed"></a>
###Feed Module  
**Views:** feed view  
**Templates:** feed template, post template, comment template    
**Forms:** post form, comment form   
**Models:**  post model,  comment model

**User Stories:**  
* As an author I want to make posts  
* As an author, posts I make can be in simple plain text
* As an author, posts I make can be in markdown (commonMark is good)
* As an author, I want to delete my own posts.  
* As an author, I want to be able to use my web-browser to manage/author my posts  
* As an author, I want to comment on posts that I can access  


![Feed Mockup](https://github.com/Tamarabyte/cmput410-project/blob/master/Mockups/main_feed.png?raw=true)  

<a href="#user"></a>
###User Module   
**Views:** user profile view, user edit view    
**Templates:** user profile template, user edit template    
**Forms:** user edit form    

**User Stories:**  
* As an author, I want to pull in my github activity to my “stream”  
* As an author, I want to post posts to my “stream”  
* As an author, I want to be able to use my web-browser to manage my profile
* As an author, other authors cannot modify my data  



![User Profile Mockup](https://github.com/Tamarabyte/cmput410-project/blob/master/Mockups/users_profile.png?raw=true)  
![Other User Mockup](https://github.com/Tamarabyte/cmput410-project/blob/master/Mockups/other_users.png?raw=true)  
![User Edit Mockup](https://github.com/Tamarabyte/cmput410-project/blob/master/Mockups/edit_profile.png?raw=true)  

<a href="#friends"></a>
###Friends Module 
**Views:** friends view (js popup), friend request view (js popup)   
**Templates:** friends template, request template   
**Models:** friends model  

**User Stories:**  
* As an author, my server will know about my friends  
* As an author, When I befriend someone it follows them, only when the other authors befriends me do I count as a real friend.  
* As an author, I want to know if I have friend requests.  
* As an author, my server will know about my friends
* As an author, When I befriend someone it follows them, only when the other authors befriends me do I count as a real friend.  
* As an author, I want un-befriend local and remote authors  
* As a server admin, I don’t want to do heavy setup to get the posts of my author’s friends.

![Friends Mockup](https://github.com/Tamarabyte/cmput410-project/blob/master/Mockups/friends.png)  
![Request Mockup](https://github.com/Tamarabyte/cmput410-project/blob/master/Mockups/requests.png?raw=true)  

<a href="#image"></a>
###Image Module  
**Models:**  image model  

Edit to: post form,  feed view  

**User Stories:**  
* As an author, posts I create can link to images.  
* As a server admin, images can be hosted on my server.  

<a href="#perms"></a>
###Permission Module  
**Models:**  permission model (public, friends of friends, friends, local friends, user, private)   
**Admin:**  permission admin view  

Edit to:  post form, feed view  

**User Stories:**  
* As an author, posts I create be private to me  
* As an author, posts I create be private to another author  
* As an author, posts I create be private to my friends  
* As an author, posts I create be private to friends of friends  
* As an author, posts I create be private to only friends on my host  
* As an author, posts I create can be public  
* As an author I should be able to browse the public posts of everyone  
* As an author I should be able to browse the posts of others depending on my status  
* As an author, I want to feel safe about sharing images and posts with my friends – images should not publicly accessible without authentication.  

<a href="#search"></a>
###Search Module  
**Views:** search view    
**Templates:** search results template     

![Search Mockup](https://github.com/Tamarabyte/cmput410-project/blob/master/Mockups/search.png?raw=true)  

<a href="#connect"></a>
###Connect Module  
**Nodes:** nodes model  
**Admin:** nodes admin view, server    

**User Stories:**  
* As a server admin, node to node connections can be authenticated with HTTP Basic Auth
* As a server admin, I can disable the node to node interfaces for connections that are not authenticated!
* As a server admin, I want to be able to add nodes to share with
* As a server admin, I want to be able to remove nodes and stop sharing with them.
* As a server admin, I can limit nodes connecting to me via authentication.
* As a server admin, I want to share or not share posts with users on other servers.
* As a server admin, I want to share or not share images with users on other servers.