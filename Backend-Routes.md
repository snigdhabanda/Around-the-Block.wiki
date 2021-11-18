### users

`GET users/`

**note to frontend:**

needed key => filter: string (for search name)

`GET users/current` (for user profile page)

`POST users/register`

`POST users/login`

`PATCH users/:id` 

**note to frontend: update route should be triggered when** 
1. user update name/email (needed key => name: string, email: string)
2. user create an event (needed key => eventsHosted: objectId) 
3. user join an event (needed key => eventsJoined: objectId) 

`PATCH users/:id/unfriend`

**note to frontend: this route is triggered when user unfriend someone**

needed key => friends: objectId

`DELETE users/user_id` -bonus

### events

`GET events`

`POST events`

`PATCH events/event_id`

`DELETE events/event_id`

### friendsRequests

`GET friends_request/` (will get all the invites to the current user)

`POST friends_request/newRequest` 

**note to frontend**

needed key: recipient: objectId

`PATCH friends_request/updateRequest`

**note to frontend**

needed key: status: either 'approved' or 'denied'


### eventsInvitation

`GET event_invitation/invitation_id` **not implementing this for now**

`POST event_invitation`

`PATCH event_invitation/invitation_id`

`DELETE event_invitation/invitation_id` 


