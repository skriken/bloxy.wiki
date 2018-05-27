Hey, thanks for using bloxy!
<br>
Please follow this simple getting started tutorial on how to use bloxy if it is your first time!
<br>

In order to use this module in your NodeJS project, please open the terminal in the project folder and enter `npm install bloxy`.
<br>

Wait for the installation to complete, then in your code add this little piece of code:
<br>
`const roblox = require('bloxy')`
<br>

Now, here's something you must do. bloxy is based on Classes, so to make sure you get it to work, you have to create a new "roblox" class. Below is an example of how it is done:
<br>
`var rbx = new roblox()`
<br>

Now that you've done that, it is time to log in (if you do not need/want to log in, you can just scroll down till the end)
<br>
With bloxy, there are two different ways to log in. The first one is by providing the username and password, the second one is to provide the cookie ".ROBLOSECURITY".

Here is how: 
<br>

```JavaScript
const roblox = require('bloxy')

// with username and password:
var rbx = new roblox({
     username: 'Username',
     password: 'Password'
})

// OR with cookie
var rbx = new roblox({
    cookie:'.ROBLOSECURITY COOKIE'
})

// Then to log in:
rbx.login().then( () => {
     console.log(`Logged in as ${rbx.account.username}`)
})


```
<br>
There is how to log in.
Now, once you log in, you can access your own profile details with `rbx.account` (see Class User).

For an example, say we want to detect when new wall posts are made in a group, and delete them if the authors are assumed to be bots. 

Now, bloxy is a bit different from other modules, so in order to check when they are being posted, you first have to get the group by id. 

This is done like this:

```JavaScript
var groupId = 3544434

rbx.getGroup(groupId).then(group=>{
      
})
```

What that does, is to get a group by id and make it a class and then return it.
Next, is to create a new listener, like this:

```JavaScript
var onWallPost = new group.onWallPost(group)

onWallPost.on('posts', function(newPosts) {
      
})
```

As you see, you will have to provide the group class when doing this.
(Also note that different events have different event names, group shouts have the event 'shout', etc.)

Alright, now we have made the code for getting a group and for listening to new posts, all that's left is to iterate through each new post and see if the code assumes it is a bot, and if it is, delete the post.

```JavaScript

newPosts.forEach(post=>{
     post.isBot().then(isBot=>{
         // isBot is a boolean
            if (isBot) return post.delete();
     })
})
```

That's it, nothing else to add (unless you want to). Now your whole code should be like following:


```JavaScript
var groupId = 3544434

rbx.getGroup(groupId).then(group => {
    var onWallPost = new group.onWallPost(group)

    onWallPost.on('posts', function (newPosts) {
        newPosts.forEach(post => {
            post.isBot().then(isBot => {
                // isBot is a boolean
                if (isBot) return post.delete();
            })
        })
    })
})


```


There's the whole code of how to do it, remember that you have to be logged in, and that the authenticated user has privelegies to delete posts and see the wall. Please, continue to read the documentation and see other tutorials.