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
  | UserID | UUID | 
  | Name | String | varchar(32)?
  | LastActed | Date/Time 
  | joined | Date/Time 
  | Bio | String | varchar(10,000)?
  | Comments Score | Integer | signed Integer 32 |  
  | Posts Score | Integer | signed Integer 32 |  
  | Comments | List<Comments> |  
  | Posts | List<Posts> |  
  | Messages | List<Message_list> |  
  | Hidden Messages | List<Message_list> |  
  | Awards | List<Award> |  
  | allowedMessages | Boolean |  
  |   |   |  
Community |   |   |  
  | CommunityID | UUID |  
  | Name | String | varchar(100)?
  | Description | String | varchar(10,000)?
  | population | Integer | Unsigned Integer 32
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
  | Title | String | varchar(128)?
  | Url | string | varchar(4096)  
  | Body | String | varchar(40,000)
  | Rating | Integer | signed integer 32
  | Author | UUID | Ref\<User\>
  | Date Posted | Date/Time |  
  | Comments | List<Comment> |  
  | Is Locked | Boolean |  
  | Is Archived | Boolean |  
  | CommunityID | UUID |  
  | is Approved | boolean |  
  | Last Edited | Date/Time |  
  | Is Deleted | Boolean |  
  | Is user Deleted | Boolean |  
  |   |   |  
Comment |   |   |  
  | CommentID | UUID |  
  | Post | Post |  UUID
  | Author | User |  UUID
  | Body | String | varchar(40,000)
  | Rating | Integer | signed Integer 32
  | Date Posted | Date/Time |  
  | Parent Comment | Comment | 
  | Is Approved | Boolean |  
  | Last Edited | Date/Time |  
  | Is Deleted | Boolean |  
  | Is user Deleted | Boolean |  
  | Up Votes | Integer | unsigned Integer 32 |
  | Down Votes | Integer | unsigned Integer 32 |
  |   |   |  
MessageList |   |   |
  | MessageListID | UUID |  
  | Sender | User |  
  | users | List<User> |  
  | Messages | List<Message> |  
  |   |   |  
Tags |   |   |
  | TagID | UUID |  
  | Tag | String | varchar(255)
  |   |   |  
TagsTable |   |   |
  | TagID | UUID |  
  | taggedID | UUID | it'll be fine...
  | type | enum | community or post or whatever
  |   |   |  
Rewards|   |   | Things to be awarded
  | RewardID | UUID |  
  | reward | String | varchar(255)
  | minimumrequirements | int | unsigned Integer 32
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
  | Description | string | varchar(2048)
  | mandatory | boolean |
  |   |   |
Reports |   |   |
  | ReportID | UUID |
  | ReporterID | UUID |
  | ReportedID | UUID |
  | Body | string | varchar(2048) |
  |   |   | 
Message |   |   |
  | ID | UUID |  
  | messageList | MessageList |    
  | Author | User |  
  | Timestamp | Timestamp |  
  | Content | String | varchar(40,000)
  |   |   |  
Mod queue | //to do |   |  

