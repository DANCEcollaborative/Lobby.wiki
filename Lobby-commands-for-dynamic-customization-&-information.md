### Following are some `curl` commands for dynamically customizing the Lobby's behavior, along with brief explanations, plus a couple of commands for simply getting the Lobby's state.

These commands could be useful, for instance, if we want to let the last singleton user do a session on her/his own, or alternatively, if we want the user to be added to a room that is already overfilled. There can be interactions between the parameters, and new values will stay in place until either they are changed again or the Lobby is restarted, so use them carefully, if at all.

***


## ROOM ALLOCATION
**TARGET_USERS_PER_ROOM** = `4`

* The target or ideal number of users per room. 
* Command: `curl -X PUT SERVER_ADDRESS/targetUsers/TARGET_NUMBER`
* E.g.: `curl -X PUT https://bazaar.lti.cs.cmu.edu/targetUsers/4`

**MIN_USERS_PER_ROOM** = `2`

* The minimum number of users to be assigned to a room.
* Command: `curl -X PUT SERVER_ADDRESS/minUsers/MIN_USERS`
* E.g.: `curl -X PUT https://bazaar.lti.cs.cmu.edu/minUsers/2`
* Note: If you change this value to, e.g., '1' for a particular situation, remember to set it back. '2' is a good default value.

**MAX_USERS_PER_ROOM** = `5`

* The maximum number or users to be assigned to a room.
* Command: `curl -X PUT SERVER_ADDRESS/maxUsers/MAX_USERS`
* E.g.: `curl -X PUT https://bazaar.lti.cs.cmu.edu/maxUsers/5`
 
**nextRoomNum** = (varies widely)

* The room number to be assigned to the next room.
* Command: `curl -X PUT SERVER_ADDRESS/roomNum/NEXT_ROOM_NUMBER`
* E.g.: `curl -X PUT https://bazaar.lti.cs.cmu.edu/roomNum/2000`
 
**Delete a Room** -- Use with great caution. 

* Deletes a room along with the room's users, from the Lobby database. The primary reason to delete a room is so that Lobby can re-assign the room's users to a different room in the near term. 
* **Important Note**: The users must be deleted **both** within the Lobby and *within the Kubernetes system* before they try to login again in order for re-assignment to work. Over a longer term -- currently, 130 minutes -- Lobby will delete the room and its users from its database anyway so that users can be reassigned. Before a room has been deleted from the Lobby database, Lobby will reassign users to the same room where they were previously assigned in order to handle users logging out and back in again while their session is in progress.
* Command: `curl -X PUT SERVER_ADDRESS/deleteRoom/<roomname>`
* E.g.: `curl -X PUT https://bazaar.lti.cs.cmu.edu/deleteRoom/room0000`. The \<roomname\> value is the name that Lobby uses, which is the suffix of the longer room name that the Sail() server uses. E.g., for Lobby room name `room0000`, the Sail() server might use room name `ope-learn-practice-7mfej2fo-room0000` (this is the module slug name followed by the room name).  
* Sample for deleting a room -- say, opesession name `ope-learn-practice-7mfej2fo-room0000` -- **on both the Kubernetes system and Lobby**:
   1. `kubectl delete opesession ope-learn-practice-7mfej2fo-room0000`
   2. `curl -X PUT https://bazaar.lti.cs.cmu.edu/deleteRoom/room0000`
 

 
**Delete a User** -- Use with great caution. 

* Deletes a user from the Lobby database. The primary reason to delete a user is so that Lobby can re-assign the user to a different room in the near term. **Note**: The user must also be deleted within the Kubernetes system before the user tries to login again in order for re-assignment to take work. Over a longer term -- currently, 120 minutes -- Lobby will delete the user from its database anyway so that the user can be reassigned. Before a user has been deleted from the Lobby database, Lobby will reassign a user to the same room where they were previously assigned in order to handle a user logging out and back in again while their session is in progress.
* Command: `curl -X PUT SERVER_ADDRESS/deleteUser/<username>`
* E.g.: `curl -X PUT https://bazaar.lti.cs.cmu.edu/deleteUser/user000-at-andrew-cmu-edu`.



***


## TIME CONSTANTS
### All times are in seconds.

**MAX_WAIT_TIME_FOR_SUBOPTIMAL_ASSIGNMENT** = `30`

* The maximum amount of time, in seconds, that a user will wait before being assigned suboptimally if such an assignment is possible. A suboptimal assignment is either to a new room with less than the target number of users per room (**TARGET_USERS_PER_ROOM**) or to a room that will be overfilled because it already has at least the target number of users.
* Command: `curl -X PUT SERVER_ADDRESS/subAssignWait/WAIT_TIME`
* E.g.: `curl -X PUT https://bazaar.lti.cs.cmu.edu/subAssignWait/30`


**MAX_WAIT_TIME_UNTIL_GIVE_UP** = `5 * 60`

* The maximum amount of time, in seconds, that a user will wait for a room assignment before the request for a room assignment times out. 
* Command: `curl -X PUT SERVER_ADDRESS/giveUpWait/WAIT_TIME`
* E.g.: `curl -X PUT https://bazaar.lti.cs.cmu.edu/giveUpWait/300`


**MAX_ROOM_AGE_FOR_NEW_USERS** = `10 * 60`

* The maximum age of a room, in seconds, that can still be assigned new users. I.e., a room with less than **MAX_USERS_PER_ROOM** users that was created less than or equal to **MAX_ROOM_AGE_FOR_NEW_USERS** seconds ago could still be assigned new users. 
* Command: `curl -X PUT SERVER_ADDRESS/maxRoomAge/MAX_ROOM_AGE`
* E.g.: `curl -X PUT https://bazaar.lti.cs.cmu.edu/maxRoomAge/600`


***


## SERVER CONTEXT 
**Update module slug** = (varies widely)

* Changes the module slug used for new room assignments. The module slug value is typically unique for each activity and semester.
* Command: `curl -X PUT SERVER_ADDRESS/moduleSlug/<module slug>`
* E.g.: `curl -X PUT https://bazaar.lti.cs.cmu.edu/moduleSlug/ope-learn-domain-ana-ucm5hl6q`.


**REQUEST_PREFIX** = `https://ope.sailplatform.org/api/v1`

* The prefix of the URL to send session requests to the server. E.g., `https://ope.sailplatform.org/api/v1`
* Important: For the prefix to be sent and received successfully, some characters must be encoded. E.g.:
   * ":" => %3A
   * "/" => %252F
* Command: `curl -X PUT SERVER_ADDRESS/requestPrefix/PREFIX`
* E.g.: `curl -X PUT "https://bazaar.lti.cs.cmu.edu/requestPrefix/https://bazaar.lti.cs.cmu.edu/requestPrefix/"https%3A%252F%252Fope.sailplatform.org%252Fapi%252Fv1"`


**Namespace** = `default`

* The namespace to be used in requests to the server. For instance, for the Sail() Kubernetes server, the namespace is `default`.
* Command: `curl -X PUT SERVER_ADDRESS/namespace/NAMESPACE`
* E.g.: `curl -X PUT https://bazaar.lti.cs.cmu.edu/namespace/default`


***


## INFORMATIONAL
**PRINT ROOMS**

* Print out a list of the current room assignments.
* Command: `curl -X PUT SERVER_ADDRESS/printRooms`
* E.g.: `curl -X PUT https://bazaar.lti.cs.cmu.edu/printRooms`


**PRINT VALUES**

* Print out a list of the current values of the parameters on this page, plus the endpoints to change them. Also prints additional commands like `deleteRoom`, `deleteUser`, `printRooms`, and `printValues`.
* Command: `curl -X PUT SERVER_ADDRESS/printValues`
* E.g.: `curl -X PUT https://bazaar.lti.cs.cmu.edu/printValues`


