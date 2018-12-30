So you want to add a story to the game? This tutorial should help you get started.

### Basic Story Template
```python
# Must be included
SCENE MyStory
SCENE_SUB By Bowserinator
SCENE_START first_node

# The "nodes" of our story
CHATNODE first_node
You sit in a coffee shop. In front of you is a phone, 
newspaper and a cup of coffee. What do you do?
- Check your phone GOTO phone
- Read newspaper   GOTO newspaper
- Drink coffee     GOTO coffee

CHATNODE phone
You check your phone.
- Check social media GOTO social_media
- Look at memes      GOTO memes
- Read a book        GOTO book

CHATNODE social_media
You browse social media. Where did the time go?
- [Continue] GOTO end

CHATNODE memes
You look at some memes. Your happiness increases!
- [Continue] GOTO end

CHATNODE book
You read an exciting book.
- [Continue] GOTO end

CHATNODE newspaper
You open up the newspaper
- Read science news  GOTO science_news
- Read social news   GOTO social_news
- Read business news GOTO business_news

CHATNODE science_news
Scientists just discovered <insert cool thing here>!
- [Continue] GOTO end

CHATNODE social_news
<Celebrity> does something
- [Continue] GOTO end

CHATNODE business_news
Business is good!
- [Continue] GOTO end

CHATNODE coffee
You drink your coffee! You're more awake now!
- [Continue] GOTO end

# Display text and end story after 2000 ms (2s)
CHATNODE end 2000
Satisfied with your stay, you go home.
<timeout>
GOTO ending_one
</timeout>

# Define a chatnode with a <command> to end the story to define
# an ending point
CHATNODE ending_one
<command>
conversation.end("Id of the next scene (chapter) to go to");
</command>
```

### Breakdown
```python
# Must be included
SCENE MyStory
SCENE_SUB By Bowserinator
```
This defines the title and subtitle for the scene/chapter. In the game, the title is usually something like "Chapter 1", while the subtitle is the name of the scene, ie "Newfound Knowledge". However, if you're making your own, it can be anything you want really.

```python
SCENE_START first_node
```
Tells the game the ID of the first node to go to. You can also use RAND or insert your own java code (See syntax) if you want. Anything you can put in a GOTO statement you can put here.

```python
CHATNODE first_node
```
Create a chat node with id `first_node`. Everything after up to the next CHATNODE or important tag is considered part of the chat node. Ids cannot contain spaces.

```python
You sit in a coffee shop. In front of you is a phone, 
newspaper and a cup of coffee. What do you do?
- Check your phone GOTO phone
- Read newspaper   GOTO newspaper
- Drink coffee     GOTO coffee
```
Any text after that's not part of a choice or inside a tag (See syntax) will be added to the chatnode text. Newlines are ignored, so you can space your text over multiple lines. 

Each choice is defined like this (See syntax for more ways to use TODO)
```python
- Text here (Note space after -) GOTO next_id_to_goto
```
Sometimes you want your choice to have a different label, ie your choice might be labeled `[Talk about math]` while what your player actually says is `Math is cool!`. In which case, you can do the following:
```python
<choice>
<label>[Talk about math]</label>
Math is cool!
GOTO next_id
</choice>
```

If you use the `<choice>` tag, the GOTO must be on a seperate line.

### Timeouts
The `CHATNODE` also has a second parameter, which is timeout (ms). If you don't answer within that amount of time, it defaults to the `<timeout>` tag (Which is the same as a `<choice>` tag). For example, here it waits 2000 ms (Since you have no other choices) then goes to `ending_one`.
```python
CHATNODE end 2000
Satisified with your stay, you go home.
<timeout>
GOTO ending_one
</timeout>
```

### Endings
Endings are defined in the following format
```python
CHATNODE ending_one
<command>
conversation.end("Id of the next scene (chapter) to go to");
</command>
```
---
For a more in-depth exploration of stories, see the Syntax page. You can also embed java code. See the Java code page for more information on that.
