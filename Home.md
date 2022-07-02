Welcome to the ass4 wiki!

Web API – wiki

Build a .NET WebApi application using Visual Studio or Visual Studio Code.

It will act as an API server providing a set of CRUD endpoints as well as an aggregation one. Use https://jsonplaceholder.typicode.com/ as a datasource and more specifically the following 3 resources.

/posts
/users
/albums

All endpoints must be behind an /api/ prefix.

The CRUD routes are only applicable to the posts resource while the aggregated one, which should be called /collection, is a simple GET method.

Every endpoint must be protected by an Auth layer and only reply 200 when the 'Authorization' header is present in every request. The value of the header should be a token of 'Bearer af24353tdsfw' and if it's missing or invalid the server response must be a 501.  The /collection route is aggregating all 3 resources returning a collection of only 30 items each of which should contain random items from each resource, finally looking something like this [{"post": {...},"album": {...}"user": {...}},...] 

We do not care about the extra items remaining from each resource.

You will have 24h to complete this test. If you finish earlier, make sure you test your code and go for the bonus points. Submit your test by sending us your github repo where you uploaded your code to.  

Some tips:·
Use WebApi frameworkand C# .NET.
Provide instructions on how to install and test The easier it is to test the more we will like it. ·
Focus on future proofing your code
You get bonus points for:·
Providing good documentation·
Having a solid code structure 





Endpoints

Collections
/api/v1/collections/get-all
Albums
/api/v1/albums/get-all
/api/v1/albums/album ([/api/v1/albums/album?id=2](https://localhost:7107/api/v1/posts/post?id=2))
/api/v1/albums/create
/api/v1/albums/delete ([/api/v1/albums/delete?id=2](https://localhost:7107/api/v1/posts/post?id=2))
/api/v1/albums/update ([/api/v1/albums/update?id=2](https://localhost:7107/api/v1/posts/post?id=2))
Posts
/api/v1/posts/get-all
/api/v1/posts/post ([/api/v1/posts/post?id=2](https://localhost:7107/api/v1/posts/post?id=2)) 
/api/v1/posts/create 
/api/v1/posts/delete ([/api/v1/posts/delete?id=2](https://localhost:7107/api/v1/posts/post?id=2))
/api/v1/posts/update ([/api/v1/posts/update?id=2](https://localhost:7107/api/v1/posts/post?id=2))
Users
/api/v1/users/get-all
/api/v1/users/user (/api/v1/users/user?id=2)
/api/v1/users/create
/api/v1/users/delete (/api/v1/users/delete?id=2)
/api/v1/users/update (/api/v1/users/update?id=2)

Data source
	https://jsonplaceholder.typicode.com/

Authorization
	Header should be a token of 'Bearer af24353tdsfw'

Screenshot


![image](https://user-images.githubusercontent.com/8185026/176988006-ce6701ab-0d72-4668-a3f3-8e4b523b7c37.png)


Dependencies and packages 

Project is created on visual studio community 2022. It can be open on latest version of visual studio.
There are some dependencies and packages required to access this project. Please find the dependencies and packages on another screenshot.

![image](https://user-images.githubusercontent.com/8185026/176988025-980523d1-878e-45a3-b125-dd618c9e9410.png)
![image](https://user-images.githubusercontent.com/8185026/176988027-40b7291b-405a-4682-b017-d6322e1ace00.png)

 

 

Controller

There are 4 controllers in this project code. 

1)	AlbumsController.cs
2)	CollectionsController
3)	PostsController
4)	UsersController

Albums,Posts & Users controllers have   get-all, get individual, create,update,delete endpoints.
Collections controller has get-all endpoint to get 30 records from album,30 records from posts and all record from users combined.
Each endpoint requires a Bearer token value “af24353tdsfw” to access.
If token value is not present, it throws exception.  

The token provided must be invalid.

![image](https://user-images.githubusercontent.com/8185026/176988039-f0806d87-23f6-469b-abf5-e6c5b2d2cc7a.png)



Once token value “af24353tdsfw” is provided. 
![image](https://user-images.githubusercontent.com/8185026/176988047-24139b67-8fcc-43be-b6c6-f278054fc64d.png)
 

Endpoint returns result.
![image](https://user-images.githubusercontent.com/8185026/176988052-f989ae08-77bc-415c-b3d1-ce6b32ba3054.png)


I have tested on swagger and postman.