![image](https://github.com/JopMolenaar/Meesterproef-SNSimulation/assets/62010539/4d89333a-a2cb-4eac-8ffa-d433da7b0436)

## Look and feel
### Colours
For the general look of the application, we used a few simple colours:
- blue (#0075FF) is the main colour because it is a very neutral colour seen a lot in other interfaces.
- the background is a darker blueish shade of white (#D9DFE2) to provide some contast.
- the selection colour is orange, to compliment the main colour so it stands out.
- the colour for actions that remove things is red, just because we associate red with delete due to all other interfaces using it that way.

### Icons
All icons are designed to look like icons that are already familiar from social media to make them easy to recognize.

### Interactions
- **Buttons** have a rounded design with a lighter hover and focus and a darker active state to improve their affordance. Some buttons look like links, because that is the way they would be on a multipage application.
- **Number inputs** have custom increase and decrease buttons, but also still interact in their original way. The buttons improve them for mouse users, while keyboard users can use the original way to control them and will not be able to focus our buttons.

## Sections on the page
### Network Graph
The main interface of the network simulator is an improved network graph.

#### Items in the graph
The graph shows all the users and post in the network as nodes, which are connected with lines to indicate likes (orange), dislikes (grey), friends (green) and infolinks (blue). 

To make clear what is a user we've used profile images in a recognizable round shape, just like you'll see on all major social media platforms. For posts, we did the same thing, but with an icon that represents a social media post, to clearly differentiate between users and posts.

#### Selecting and connecting
In the graph, it is possible to select users, which highlights them. When a user is selected, you can click on other nodes to connect to them. Other users become friends and posts get liked. To make sure users know this is possible, we added a pre link (a connection line between the cursor and the selected node) that changes colour and clicks once the user hovers over another nodes.

### Toolbar
The toolbar on the bottom contains all the tools to do actions in the network graph. We have separated these tools in to groups to make it easier to understand what tools do what and what they effect.

- The **tools** are different cursors to do actions in the graph like selecting and adding specific nodes. We have made the actions a cursor because they happen on a specific point in the graph, that the user can easily specify by clicking on the graph.
- The **automatic tools** are for automatically adding a specified number of nodes to the graph. The number is specified in the input before the button, just like the flow of a normal web form.
- The **simulate** tools control the simulation by either doing a single step or automatically playing and pausing. The single step is for if you want to have ultimate control over the network, while just playing is for letting the simulation decide all the steps without user intervention.
- The **file** tools are for importing and exporting a network. This is an easy we of sharing network and loading predefined network files.
- Lastly, we've added a **help** button which re-opens the explanation dialog of the onboarding explained later in this document.

All the actions are supported by an icon to make you able to quickly find the different tools. Because the toolbar is very wide with all the options, it will shrink down and omit some labels when the browser window gets smaller, to make sure all the options still fit in.

### Sidebar (mobile interface)
Next to the main graph interface, we added a secondary interface on the right that represents the social media that is behind the network. Once a node is selected, this interface can be used to control the network as if seen by that account. You can do all the same actions as in the graph and also configure the user in the account page.
We added this secondary interface to make clear that the network is what is behind a social media platform. That is also why we designed this second method of interacting to look like a real social media app on a phone.