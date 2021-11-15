### users (collection)
- id
- name (key)
- email
- password
- events_planned
- events_hosted
- friends

### events
- id
- creator_id
- title 
- description 
- picture -bonus
- latitude
- longitude -click on map and get lat/long coords
- time 
- guests

### friendsRequests
- id
- requester_id
- recipient_id
- status

### eventInvitation
- id
- event_id
- inviter_id
- recipient_id
- status

### spaces (friends-invite-only)
- id
- title
- time
- guests