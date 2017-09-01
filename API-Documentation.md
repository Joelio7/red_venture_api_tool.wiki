# Welcome to the red_venture_api_tool documentation:


### Before any data can be accessed a user must be created via the following endpoint:

http :3000/signup first_name="yourname" email="youremail password="yourpassword" password_confirmation="yourpasswordagain"

**Note: Copy the Auth Token and user_id from the response. You will be using the to access different endpoints**

### Endpoint for getting all cities belonging to a state:

http GET :3000/states/New%20York/cities page==1
Authorization:'eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjo3MTgsImV4cCI6MTUwNDMwMjkyNX0.ysCBXoG0BtBLBBBpfXTSnz7TwJYJBu5bLXzueuclM4o'

**Note: any state with a space must be replaced with a percent sign. Also, each page will return 50 results. You can just change the page number param to get the next data set**

### Endpoint for creating a visit:

http POST :3000/users/visits state_name=California  city_name=Robbin Authorization:'eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjo3MTksImV4cCI6MTUwNDMxNDE5N30.sPvXHNvaY2fbsUR9c9N7_SdNVdSfheH8p9duH8j57QM'

**Note: You can only create a visit for yourself.**

### Endpoint for deleting a visit:

http DELETE :3000/users/visits/{user_id} Authorization:'eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjo3MTksImV4cCI6MTUwNDMxNDE5N30.sPvXHNvaY2fbsUR9c9N7_SdNVdSfheH8p9duH8j57QM'

**Note: You can only delete a visit if it belongs to you. You will need to know the id of the visit you want to delete**

### Endpoint for viewing a users visits:
**Note: If you want to see your visits you will need to know your user id**

http GET :3000/users/{user_id}/visits   Authorization:'eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjo3MTgsImV4cCI6MTUwNDMwMjkyNX0.ysCBXoG0BtBLBBBpfXTSnz7TwJYJBu5bLXzueuclM4o'

### Endpoint for viewing states a user has visited:

http GET :3000/users/{user_id}/visits/states   Authorization:'eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjo3MTgsImV4cCI6MTUwNDMwMjkyNX0.ysCBXoG0BtBLBBBpfXTSnz7TwJYJBu5bLXzueuclM4o'





