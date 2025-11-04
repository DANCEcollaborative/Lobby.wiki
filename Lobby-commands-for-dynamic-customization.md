### Following are some `curl` commands for dynamically customizing the Lobby's behavior, along with brief explanations.

These commands could be useful, for instance, if we want to let the last singleton user do a session on her/his own, or alternatively, if we want the user to be added to a room that is already overfilled. There can be interactions between the parameters, and new values will stay in place until either they are changed again or the Lobby is restarted, so use them carefully, if at all.

***


## ROOM ALLOCATION
**TARGET_USERS_PER_ROOM** = 4

* The target or ideal number of users per room. 
* Command: `curl -X PUT SERVER_ADDRESS/lobbyTargetUsers/TARGET_NUMBER`
* E.g.: `curl -X PUT https://bazaar.lti.cs.cmu.edu/lobbyTargetUsers/4`

**MIN_USERS_PER_ROOM** = 2

* The minimum number of users to be assigned to a room.
* Command: `curl -X PUT SERVER_ADDRESS/lobbyMinUsers/MIN_USERS`
* E.g.: `curl -X PUT https://bazaar.lti.cs.cmu.edu/lobbyMinUsers/2`
* Note: If you change this value to, e.g., '1' for a particular situation, remember to set it back. '2' is a good default value.

**MAX_USERS_PER_ROOM** = 5

* The maximum number or users to be assigned to a room.
* Command: `curl -X PUT SERVER_ADDRESS/lobbyMaxUsers/MAX_USERS`
* E.g.: `curl -X PUT https://bazaar.lti.cs.cmu.edu/lobbyMaxUsers/5`
 
**nextRoomNum** = (varies widely)

* The room number to be assigned to the next room.
* Command: `curl -X PUT SERVER_ADDRESS/lobbyRoomNum/NEXT_ROOM_NUMBER`
* E.g.: `curl -X PUT https://bazaar.lti.cs.cmu.edu/lobbyRoomNum/2000`
 
**Delete a Room** -- Use with great caution. 

* Deletes a room along with the room's users, from the Lobby database. The primary reason to delete a room is so that Lobby can re-assign the room's users to a different room in the near term. **Note**: The users must also be deleted within the Kubernetes system before they try to login again in order for re-assignment to work. Over a longer term -- currently, 130 minutes -- Lobby will delete the room and its users from its database anyway so that users can be reassigned. Before a room has been deleted from the Lobby database, Lobby will reassign users to the same room where they were previously assigned in order to handle users logging out and back in again while their session is in progress.
* Command: `curl -X PUT SERVER_ADDRESS/lobbyDeleteRoom/<roomname>`
* E.g.: `curl -X PUT https://bazaar.lti.cs.cmu.edu/lobbyDeleteRoom/room9070`. The \<roomname\> value is the name that Lobby uses, which is the suffix of the longer room name that the Sail() server uses. E.g., for Lobby room name `room9070`, the Sail() server might use room name `ope-learn-domain-ana-ucm5hl6q-room9070`. 
* Sample for deleting a room -- say, opesession name 'ope-learn-practice-7mfej2fo-room1000' -- on both the Kubernetes system and Lobby:
    * `kubectl delete opesession ope-learn-practice-7mfej2fo-room1000`
    * `curl -X PUT https://bazaar.lti.cs.cmu.edu/lobbyDeleteRoom/room1000`
 

 
**Delete a User** -- Use with great caution. 

* Deletes a user from the Lobby database. The primary reason to delete a user is so that Lobby can re-assign the user to a different room in the near term. **Note**: The user must also be deleted within the Kubernetes system before the user tries to login again in order for re-assignment to take work. Over a longer term -- currently, 120 minutes -- Lobby will delete the user from its database anyway so that the user can be reassigned. Before a user has been deleted from the Lobby database, Lobby will reassign a user to the same room where they were previously assigned in order to handle a user logging out and back in again while their session is in progress.
* Command: `curl -X PUT SERVER_ADDRESS/lobbyDeleteUser/<username>`
* E.g.: `curl -X PUT https://bazaar.lti.cs.cmu.edu/lobbyDeleteUser/user000-at-andrew-cmu-edu`.
 
**Update module slug** 

* Changes the module slug used for new room assignments. The module slug value is typically unique for each activity and semester.
* Command: `curl -X PUT SERVER_ADDRESS/lobbyModuleSlug/<module slug>`
* E.g.: `curl -X PUT https://bazaar.lti.cs.cmu.edu/lobbyModuleSlug/ope-learn-domain-ana-ucm5hl6q`.


***


## TIME CONSTANTS
### All times are in seconds.

**MAX_WAIT_TIME_FOR_SUBOPTIMAL_ASSIGNMENT** = 30

* The maximum amount of time a user will wait before being assigned suboptimally if such an assignment is possible. A suboptimal assignment is either to a new room with less than the target number of users per room (**TARGET_USERS_PER_ROOM**) or to a room that will be overfilled because it already has at least the target number of users.
* Command: `curl -X PUT SERVER_ADDRESS/lobbyMaxSubAssign/WAIT_TIME`
* E.g.: `curl -X PUT https://bazaar.lti.cs.cmu.edu/lobbyMaxSubAssign/30`


**MAX_WAIT_TIME_UNTIL_GIVE_UP** = 5 * 60

* The maximum amount of time a user will wait for a room assignment before the request for a room assignment times out. 
* Command: `curl -X PUT SERVER_ADDRESS/lobbyMaxGiveUp/WAIT_TIME`
* E.g.: `curl -X PUT https://bazaar.lti.cs.cmu.edu/lobbyMaxGiveUp/300`


**MAX_ROOM_AGE_FOR_NEW_USERS** 10 * 60

* The maximum age of a room that can still be assigned new users. I.e., a room with less than **MAX_USERS_PER_ROOM** users that was created less than or equal to **MAX_ROOM_AGE_FOR_NEW_USERS** seconds ago could still be assigned new users. 
* Command: `curl -X PUT SERVER_ADDRESS/lobbyMaxRoomAge/MAX_ROOM_AGE`
* E.g.: `curl -X PUT https://bazaar.lti.cs.cmu.edu/lobbyMaxRoomAge/600`


