## Bloxy_noAuth class

This page documents all methods of the Bloxy_noAuth class

***

[](#top)
 - **Methods**
    
    - [canManageAsset](#canmanageasset)
    - [getFollowers](#getfollowers)
    - [getFollowing](#getfollowing)
    - [getFriends](#getfriends)
    - [getNumFriends](#getnumfriends)
    - [getUser](#getuser)
    - [getUserGroups](#getusergroups)
    - [getUserPlaces](#getuserplaces)
    - [getUserPrimaryGroup](#getuserprimarygroup)
    - [getUserRobloxBadges](#getuserrobloxbadges)
    - [isAssumedBot](#isassumedbot)
    - [isFriends](#isfriends)
    - [isNameTaken](#isnametaken)
    - [login](#login)
    - [ownsAsset](#ownsasset)
    - [searchUsers](#searchusers)

***

### canManageAsset
##### userId, assetId
Checks if the user (identified by userId) can manage the asset (identified by its id)

**Parameters**
- userId (Number)
- assetId (Number)

**Returns**
- promise<Boolean>

**Example**
```JavaScript
.canManageAsset(1, 2).then(canManage=>{
    console.log("Can manage: " + canManage)
})
```

***


### getFollowers
##### userId, (page)
Gets the user's followers, optional with page to retrieve

**Parameters**
- userId (Number)
- (page) (Number)

**Returns**
- Promise<Object>
- Object {
    * userId: Number,
    * totalFollowers: Number,
    * currentPage: Number,
    * totalPages: Number,
    * friendsType: String,
    * followers: Array<[Follower](FollowerClassLink)>
}

**Example**
```JavaScript
.getFollowers(18442032).then(response=>{
    console.log("Total followers: " + response.totalFollowers);
    response.followers.forEach(follower=>{
        console.log(follower);
    })
})
```


***


### getFollowing
##### userId, (page)
Gets the users the user (identified by their userId) is following

**Parameters**
- userId (Number)
- (page) (Number)

**Returns**
- Promise<Object>
- Object {
    * userId: Number
    * totalFollowers: Number
    * currentPage: Number
    * pageSize: Number
    * totalPages: Number
    * friendsType: String
    * following: Array<Follower>
}

**Example**

```JavaScript
.getFollowing(18442032, 2).then(response=>{
    console.log("Total followers: " + response.totalFollowers);
    response.following.forEach(following=>{
        console.log(following);
    })
})
```


***


### getFriends
##### userId, (page)
Gets the user's friends (identified by userId)

**Parameters**
- userId (Number)
- (page) (Number)

**Returns**
- Promise<Array<[PartialUser](PartialUserClassLink)>>

**Example**
```JavaScript
.getFriends(18442032).then(friends=>{
    // get first in the array
    let getFriend = friends.shift();
    console.log(getFriend.username);
})
```


***


### getNumFriends
###### userId
Gets the user's total amount of friends (identified by their userId)

**Parameters**
- userId (Number)

**Returns**
- Promise<Number>

**Example**
```JavaScript
.getNumFriends(18442032).then(totalFriends=>{
    console.log("Total amount of friends: " + totalFriends);
})
```


***

### getUser
##### userId|username, specified
Gets a user either by userId or name

**Parameters**
- userId (Number) OR username (String)
- (specified) (String)

**Returns**
- Promise<[FullUser](FullUserClassLink)>

**Example**
```JavaScript
// Get user by id without specifying
// Must provide number
.getUser(18442032)
// Get user by name
.getUser('CodeTheIdiot')
// Get user by name, when the name is numbers etc.
.getUser(132, 'string')
```


***

### getUserGroups
##### userId
Gets the user's groups (identified by their userId)

**Parameters**
- userId (Number)

**Returns**
- Promise<Array<[MemberGroup](MemberGroupClassLink)>>

**Example**
```JavaScript
.getUserGroups(18442032).then(groups=>{
    let firstGroup = groups.shift();
    console.log("Group name: " + firstGroup.partialGroup.name)
})
```


*** 


### getUserPlaces
##### userId, (page)
Gets the user's places (identified by their userId)

**Parameters**
- userId (Number)
- (page) (Number)

**Returns**
- Promise<Object>
- Object {
    * totalItems: Number
    * start: Number
    * end: Number
    * currentPage: Number
    * nextPage: Number
    * itemsPerPage: Number
    * pageType: String
    * places: Array<[UserPlace](UserPlaceClassLink)>
}

**Example**
```JavaScript
.getUserPlaces(18442032).then(response=>{
    console.log("Total items: " + response.totalItems);
})
```


***


### getUserPrimaryGroup
##### userId
Gets the user's primary group (if any)

**Parameters**
- userId (Number)

**Returns** 
- [MemberGroup](MemberGroupClassLink) | null

**Example**
```JavaScript
.getUserPrimaryGroup(18442032).then(primaryGroup=>{
    if (primaryGroup) {
        console.log("Group id: " + primaryGroup.partialGroup.groupId);
    }
})
```


***


### getUserRobloxBadges
##### userId
Gets the user's roblox badges

**Parameters**
- userId (Number)

**Returns**
- Promise<Array<[RobloxBadge](RobloxBadgeClassLink)>>

**Example**
```JavaScript
.getUserRobloxBadges(18442032).then(badges=>{
    console.log(badges)
})
```

***


### isAssumedBot
##### userId
Checks typcal signs on the user, with different weight on each area, sums the weight and checks if it's x or more. The calculations are not based on any machine learning technique etc. TL-DR; assumes if it is a bot or not

**Parameters**
- userId (Number)

**Returns**
- Promise<Boolean>

**Example**
```JavaScript
.isAssumedBot(18442032).then(isBot=>{
    //isBot = false because it's me :D
})
```


***

### isFriends
##### userId1, userId2
Checks if two users are friends or not identified by their userIds

**Parameters**
- userId1 (Number)
- userId2 (Number)

**Returns**
- Promise<Boolean>

**Example**
```JavaScript
.isFriends(1, 18442032).then(isFriends=>{
    //isFriends = false because Roblox is not friends with me D:
    console.log(isFriends);
})
```


***


### isNameTaken
##### nme
Checks if the username is taken or not

**Parameters**
- username (String)

**Returns**
- Promise<Boolean>

**Example**
```JavaScript
.isNameTaken('roblox').then(isTaken=>{
    console.log("Is taken: " + isTaken);
})
```


### login
##### (settings)
Logs in using provided credentials (either when initializing the bloxy client, or the settings when calling this method)

**Parameters**
- settings (Object)
- settings.type What to sign in with (username, email, phone)
- settings.value The value of what you chose to sign in with (username, email, phone)
- settings.password The password of the account
-settings.cookie If you'd like to login using the .ROBLOSECURITY cookie, then all you have to provide is that. For more information check the Getting started guide

**Returns**
- Promise<[Bloxy](BloxyClassLink)>

**Example**
```JavaScript
.login().then(fullClient=>{

})
// or
.login({
    cookie: 'cookie'
}).then(fullClient=>{

})
// or
.login({
    type: 'username',
    value: 'username',
    password: 'password'
}).then(fullClient=>{

})
```


***


### ownsAsset
##### userId, assetId
Checks if the user owns the asset identified by their ids

**Parameters**
- userId (Number)
- assetId (Number)

**Returns**
- Promise<Boolean>

**Example**
```JavaScript
.ownsAsset(18442032, 6969699).then(ownsAsset=>{
    console.log("Owns asset: " + ownsAsset);
})
```


***


### searchUsers
##### query, startIndex
Searches for users, starting from the `startIndex` provided or 0

**Parameters**
- query (String)
- (startIndex) (Number)

**Returns**
- Promise<Object>
- Object {
    * maxRows: Number
    * query: String
    * results: Array<[SearchResult](SearchResultClassLink)>
    * startIndex: Number
    * totalResults: Number
}

**Examples**
```JavaScript
.searchUsers('builderman').then(response=>{
    console.log("Total results: " + response.totalResults);
})
```