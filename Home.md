# Welcome to the exampletechwriting wiki!

This basic page is the start of a long and beautiful technical writing career. I'll be showing the different things markdown can do here, just for future reference. This is a basic paragraph, while the sentence above is an h1, using a "#" sign


## Here is another heading, a heading 2

It's smaller and good for adding subtopics.

### And this is heading 3

For more detailed info, or maybe steps in a process, or perhaps table headings. Just so long as they're used consistently. But wait! there's more:

#### Heading 4

##### Heading 5

###### Heading 6


By adding pound signs, you can get up to 6 headings, just like HTML!



## Adding Tables

Tables are so simple that they're difficult in markdown. We're going to be using some syntax that has to be used to set up the specific columns and rows. It's annoying, but you can always copypaste from this page, and adjust based on your needs:


### Basic Column structure

| col1 | col2 | col3 |
--- | --- | ---
| col1 text | col2 text | col3 text |

Looks alright so far. The vertical lines specify column numbers, and when something's written between them, it appears in the column. The first set is always the column headings. These are followed by the dashes, which don't have the vertical lines that bookend the whole thing. The little dashed bits represent how many columns of data will be there. Then, you repeat the column heading structure and add in the text you need. 

Now here's an example of how rows work:

### Rows and stuff

| Person | Number |
--- | ---
| Jamie | 654-998-8767 |
| Lila | 224-456-5545 |

See, they work the same as columns, in that you write them out line by line. It kind of visually represents the structure of the thing, but in a kind of unintuitive way. Markdown is weird like that. Maybe HTML could help?

### More advanced example!

| **Information type** | **Description** |
 --- | ---
| Concept | Use it to provide conceptual information, answering the question "What is this?" |
| Task | Use it to provide instructional information, answering the question "How to do this?" |
| Reference | Use it to provide additional information, such as a table with reference values, or additional information |


## Adding a Mail Link!

Here's the basic markdown syntax to add a link to an email address:

[link text](mailto:emailaddress)

so if I wanted to have someone click on something to access my email, I would use:

[click here to email me](mailto:noahwrightnaw@gmail.com)

## Images!

Here's a way to include an image into a wiki page. Keep in mind you will need to upload any images with the code tab first. The exclamation point tells the system to display the image. The bracketed text is just a way to keep track of what the image is when looking at the written content, and not on the real page. Here's Uncle Funkle from Fesh Pince.

![A cool image of Uncle Funkle](https://github.com/cosmogonicalAuthor/exampletechwriting/blob/main/Screenshot%202023-11-29%20010105.png)

## Table of Contents Setup

A table of contents works similarly to the table, in that you have to write it out with a particular representational syntax. It's mostly just a way to dileneate topics into a hierarchy, though, so nothing too crazy.

# Table of Contents
1. [Tables]( #adding-tables)
2. [Rows]( #rows-and-stuff)


## Videos!

The code puts up an image, which links to a video on youtube. This code is kind of weird on the source part. It can technically be any image, but this in particular grabs the thumbnail using some changes to the url. Other than that it's a basic div and a href job. 


<div align="left">
<a href="https://www.youtube.com/watch?v=Rot8K_Nx6Sk">
     <img src="https://img.youtube.com/vi/Rot8K_Nx6Sk/0.jpg" style="width:100%;">
</a>
</div>
