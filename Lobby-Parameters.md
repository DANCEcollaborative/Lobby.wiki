### Following are some parameters for customizing the Lobby's behavior, along with sample values and brief explanations.


***


## ROOM ALLOCATION CONSTANTS
**TARGET_USERS_PER_ROOM** = 4

* The target or ideal number of users per room. 

**MIN_USERS_PER_ROOM** = 2

* The minimum number of users to be assigned to a room.

**MAX_USERS_PER_ROOM** = 5

* The maximum number of users to be assigned to a room.
 
**FILL_ROOMS_UNDER_TARGET** = True

* Whether to assign new user(s) to any rooms that have previously been assigned with less than the target number of users. New user(s) will not be added if the room was created more than **MAX_ROOM_AGE_FOR_NEW_USERS** seconds ago.

**OVERFILL_ROOMS** = True

* Whether to overfill rooms that have previously been assigned the target number of users (**TARGET_USERS_PER_ROOM**) if there are not enough unassigned users to create a new room (**MIN_USERS_PER_ROOM**). Rooms will be overfilled only with users who have been waiting at least **MAX_WAIT_TIME_FOR_SUBOPTIMAL_ASSIGNMENT** seconds to be assigned and only if the room was created less than or equal to **MAX_ROOM_AGE_FOR_NEW_USERS** seconds ago. For instance, if there is one unassigned user, **TARGET_USERS_PER_ROOM** is 4, **MAX_USERS_PER_ROOM** is 5, the user has been waiting for at least **MAX_WAIT_TIME_FOR_SUBOPTIMAL_ASSIGNMENT** seconds, and "room101" was created less than or equal to **MAX_ROOM_AGE_FOR_NEW_USERS** seconds ago, the user will be assigned to "room101."


***


## TIME CONSTANTS
_All times are in seconds._

**MAX_WAIT_TIME_FOR_SUBOPTIMAL_ASSIGNMENT** = 30

* The maximum amount of time a user will wait before being assigned suboptimally if such an assignment is possible. A suboptimal assignment is either to a new room with less than the target number of users per room (**TARGET_USERS_PER_ROOM**) or to a room that will be overfilled because it already has at least the target number of users.

**MAX_WAIT_TIME_UNTIL_GIVE_UP** = 5 * 60

* The maximum amount of time a user will wait for a room assignment before the request for a room assignment times out. 

**MAX_ROOM_AGE_FOR_NEW_USERS** = 10 * 60

* The maximum age of a room that can still be assigned new users. I.e., a room with less than **MAX_USERS_PER_ROOM** users that was created less than or equal to **MAX_ROOM_AGE_FOR_NEW_USERS** seconds ago could still be assigned new users. 


***


## MISCELLANEOUS CONSTANTS
**moduleSlug** = (varies)

* Sail()'s "module slug" for the type of OPE session that Lobby will start a session for -- e.g., the Spring 2024 FCDS Practice OPE or the Spring 2024 Cloud P2 OPE. The moduleSlug value must match Sail's value for the OPE session.



