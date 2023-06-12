

Object Name | Field Name | Field Type | notes
-- | -- | -- | --
User |   |   |  
  | UserID | UUID | pg extension for creating UUIDs
  | Name | String | varchar(24)?
  | Bio | String | varchar(512)?
  | Comments Score | Signed Integer |  
  | Posts Score | Signed Integer |  
  | Messages | List<Message_list> |  
  | Hidden Messages | List<Message_list> |  
  | Blocked Users | List<Users> |  
  | Blocked Communities | List<Community> |  
  | Awards | List<Award> |  
  |   |   |  
Community |   |   |  
  | CommunityID | UUID |  
  | Name | String | varchar(24)?
  | Description | String | varchar(512)?
  |   |   |  
Community Roster Entry |   |   |  
  | UserID | UUID | Ref<User>
  | CommunityID | UUID | Ref<Community>
  | Admin | Boolean |  
  | Banned | Boolean |  
  |   |   |  
Vote |   |   | Unique index on combination UserID + PostID
  | UserID | UUID | Ref<User>
  | PostID | UUID | Ref<Post>
  | VoteValue | Boolean |  
  |   |   |  
Post |   |   |  
  | PostID | UUID |  
  | Type | Enum |  
  | Title | String | varchar(48)?
  | Body | String | varchar(2048) or some other large limit (otherwise a potential DOS attack) - Postgres TEXT type is quite large but
  | Rating | Integer | net upvotes (upvotes - downvotes)
  | Author | UUID | Ref<User>
  | Date Posted | Date/Time |  
  | Comments | List<Comment> |  
  | Is Locked | Boolean |  
  | Is Archived | Boolean |  
  |   |   |  
Comment |   |   |  
  | CommentID | UUID |  
  | Post | Post |  
  | Author | User |  
  | Body | String | varchar(1024) or some other large limit (maybe same as post bodies?)
  | Rating | Integer | separate upvotes/downvotes? (same as posts)
  | Date Posted | Date/Time |  
  | Parent Comment | Comment | ensure this can’t link to any comments before it at all, otherwise recursion
  | Is Locked | Boolean |  
  | Is Archived | Boolean |  
  | Up Votes | Integer | or some equiv `to keep track?
  | Down Votes | Integer | or some equiv to keep track?
  |   |   |  
MessageList |   |   |
  | MessageListID | UUID |  
  | Sender | User |  
  | Receivers | List<User> |  
  | Messages | List<Message> |  
  |   |   |  
Message |   |   |
  | ID | UUID |  
  | messageList | MessageList |    
  | Author | User |  
  | Timestamp | Timestamp |  
  | Content | String | varchar( some appropriately large number?)
  |   |   |  
Mod queue | //to do |   |  
Awards | //to do |   |  
