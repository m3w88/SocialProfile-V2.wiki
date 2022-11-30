* extract into its own special page integrated with user page as a new link tab ie similar to Fandom's messagewall
** add proper pagination [configuration variable for # of messages per page]
* add in total message counter
* add in thread subject
* award a token
* add in lock for bot accounts
* allow users to edit their own messages
* delete own thread reply
** delete their own entire thread and all replies
** archive all deleted user messages [userMessageArchive.sql]
* allow viewing deleted user messages for moderation purposes [viewdeletedusermessages]
* adjust Special:SendBoardBlast to allow sending a message blast a group of users [warnings to group of users, wiki leader for their team or welcome new members, specific usergroups]
* new type of message [confidential invite only] for group messages [staff confidential, group chats, wiki team leader to their team]
** only staff/mod/wiki team leader can create
* new type of message [staff/mod warning or sanctions] for official wiki moderation usage
** delete message action is disabled with no link showing unless mod

==Moderation Tools==
* flag threads or replies
* unlock a thread [user & mod]
* lock a thread [mod]
** thread messages can't be removed by original poster
* delete thread [mod]
* delete thread replies [mod]
* view & restore deleted messages [mod]
** allow admins to view hidden messages but not restore
* log thread/reply deletions, save into an archive table for restoring
* special:log/thread
* special:log/viewPrivateThread