Document to describe how the step function is working, what you need to look out for when you start changing the functions, what you can change and the logic behind it.



# Step function (Person class)

The person class had a couple of functions where this.step is one of them. this.step() or node.step() when the node is a person, fires a couple of functions to simulate like they have their own behavior. 

Each time you click on the step button on the website, every person reads a post, possibly forward a post they liked to their friends, maybe add friends through a post they liked, and the readers of that post also liked. And in the end they all move to their liked posts. 

## More in dept

The functions that the step() fires will be explained a little bit more right here. 

```js
    step(nodes, links) {
        this.readSocialMediaPost(nodes, links);
        this.forwardSocialMediaPost(links);
        this.manageRelationships(links);
        this.addFriendThroughContent(links);
        this.moveNode(links);
    }
```

The paramters of the `step()` are nodes and links:
The nodes map consists of persons and posts and the links map contain all edges. The difference between persons and posts is the type, but also other data is stored in that node. 

Person, post and link nodes look like this: 
```
map: 
    key() = // id of the node 
    values() = // whole node
```

In a person node you can find other maps like friends, items and infolinks where the same principal is used but the `values()` look a little different. 

```
friends and readers map: 
    key() = // id of the node 
    values() = {
            person: // the whole node, 
            score: // the score of the  friendship 
        }
```
```
items map: 
    key() = // id of the node 
    values() = {
            post: // the whole post, 
            score: // the score of the  friendship 
        }
```

