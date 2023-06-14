# What are we making? (Unsure ideas are in italics)

Snowball will be a FOSS social media platform with an FOSS API

It will have a subcommunity, post + nested comment structure with support for images, videos and urls with a upvote/downvote system

The API should take close inspiration from Reddit’s to ensure an easy switch for any third part apps that want to, and because it’s tried and tested

User profiles will work the same as Reddit, with the added ability of being able to change username after account creation.

*It may have the ability to post anonymously (this was brought up at some point? can be added later)*

As for the voting system, it should allow for upvoting and downvoting of both posts and comments, with the ability to sort by popularity.

*It may have robust moderation tools to ensure a safe and respectful community.*

*It should be highly scalable*

In the next few weeks we’ll be trying to create a prototype to generate interest and have something to show before Reddit goes dark

# Tech Stack

### Backend
NodeJS + Typescript
Prisma
PostgreSQL

### Frontend
Not decided yet

### DB Schema



Object Name | Field Name | Field Type | notes
-- | -- | -- | --
User |   |   |  
  | UserID | UUID | pg extension for creating UUIDs
  | Name | String | varchar(24)?
  | LastActed | timestamp 
  | joined | timestamp 
  | Bio | String | varchar(512)?
  | Comments Score | Signed Integer |  
  | Posts Score | Signed Integer |  
  | Comments | List<Comments> |  
  | Posts | List<Posts> |  
  | Messages | List<Message_list> |  
  | Hidden Messages | List<Message_list> |  
  | Awards | List<Award> |  
  | allowedMessages | Boolean |  
  |   |   |  
Community |   |   |  
  | CommunityID | UUID |  
  | Name | String | varchar(24)?
  | Description | String | varchar(512)?
  | population | number 
  | requiresApproval | boolean |  
  |   |   |  
Blocked |   |   |  
  | blockedID | UUID |  
  | blockeeID | UUID | 
  | type | enum | post community or user | 
  |   |   |  
Community Roster Entry |   |   |  
  | UserID | UUID | Ref\<User\>
  | CommunityID | UUID | Ref\<Community\>
  | Admin | Boolean |  
  | Banned | Boolean |  
  |   |   |  
Vote |   |   | Unique index on combination UserID + PostID
  | UserID | UUID | Ref\<User\>
  | PostID | UUID | Ref\<Post\>
  | VoteValue | Boolean |  
  |   |   |  
Post |   |   |  
  | PostID | UUID |  
  | Type | Enum |  
  | Title | String | varchar(48)?
  | Url | string | varchar(1024)  
  | Body | String | varchar(2048) or some other large limit (otherwise a potential DOS attack) - Postgres TEXT type is quite large but
  | Rating | Integer | net upvotes (upvotes - downvotes)
  | Author | UUID | Ref\<User\>
  | Date Posted | Date/Time |  
  | Comments | List<Comment> |  
  | Is Locked | Boolean |  
  | Is Archived | Boolean |  
  | CommunityID | UUID |  
  | is Approved | boolean |  
  | Last Edited | time |  
  | Is Deleted | boolean |  
  | Is user Deleted | boolean |  
  |   |   |  
Comment |   |   |  
  | CommentID | UUID |  
  | Post | Post |  
  | Author | User |  
  | Body | String | varchar(1024) or some other large limit (maybe same as post bodies?)
  | Rating | Integer | separate upvotes/downvotes? (same as posts)
  | Date Posted | Date/Time |  
  | Parent Comment | Comment | ensure this can’t link to any comments before it at all, otherwise recursion
  | Is Approved | boolean |  
  | Last Edited | time |  
  | Is Deleted | boolean |  
  | Is user Deleted | boolean |  
  | Up Votes | Integer | or some equiv `to keep track?
  | Down Votes | Integer | or some equiv to keep track?
  |   |   |  
MessageList |   |   |
  | MessageListID | UUID |  
  | Sender | User |  
  | users | List<User> |  
  | Messages | List<Message> |  
  |   |   |  
Tags |   |   |
  | TagID | UUID |  
  | Tag | String |
  |   |   |  
TagsTable |   |   |
  | TagID | UUID |  
  | CommunityId | UUID |
  | type | enum |
  |   |   |  
Rewards|   |   | Things to be awarded
  | RewardID | UUID |  
  | reward | String |
  | minimumrequirements | int |
  |   |   |
RewardedThing \<-\> Rewards |   |   | An award given to a post, comment, user, etc
  | RewardID | UUID |  
  | RewardedID | UUID |
  |   |   |  
Rewards \<-\> RewardRequirements |   |   | Things necessary to be able to award
  | RewardID | UUID |  
  | RequirementID | UUID |
  | type | enum 
  |   |   |  
Users \<-\> RewardRequirements|   |   | You have accomplished the thing necessary to award
  | RewardID | UUID |  
  | UserID | UUID |
  |   |   |  
RewardRequirements|   |   |  Requirement necessary for a given award to be awarded
  | RequirementID | UUID |  
  | Description | string |
  | mandatory | boolean |
  |   |   |
Reports |   |   |
  | ReportID | UUID |
  | ReporterID | UUID |
  | ReportedID | UUID |
  | Body | string |
  |   |   | 
Message |   |   |
  | ID | UUID |  
  | messageList | MessageList |    
  | Author | User |  
  | Timestamp | Timestamp |  
  | Content | String | varchar( some appropriately large number?)
  |   |   |  
Mod queue | //to do |   |  