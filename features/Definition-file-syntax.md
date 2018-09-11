There should be exactly one definition file.
I recommend placing it in the project root.
It contains the definitions of the categories you want to assign to your photos.
Further, here you define and execute the searches you want to run.

# Category definitions

Categories and tags are two ways for adding searchable labels to a file.
Whereas tags are more or less arbitrary words, categories have to be defined first.
You will get an error if the category is unknown.
A simple categories definition looks as follows:
```
categoriesFor occasion {
  birthday, vacation
}
```

`occasion` is the category type —  with respect to what characteristic do want to classify.
`birthday` and `vacation` are the categories.

The definition file can contain several such definitions:
```
categoriesFor person {
  parents {
    mom, dad
  },
  children {
    daughter, son
  }
}

categoriesFor place {
  home, away
}
```

This second example shows that categories are allowed to have sub-categories. The main categories for `person` are `parents` and `children`.
`mom` and `dad` are sub-categories for `parents`.
The brackets make the structure explicit and the nesting need not stop at this level.
So, `daughther` could have further sub-categories.

Category type names and categories should be more or less self-explaining.
Otherwise, assigning them and searches will not be intuitive.
However, you *can* add (short) descriptions.
These will be shown when hovering over a category name, in the outline view and in particular when using code completion.

```
categoriesFor status "work status of categorization" {
  done "finished",
  todo "something not finished" {
    titleMissing,
    categoriesIncomplete "something particular not finished"
  }
}
```

Before starting do go through your photos and entering the metadata in earnest, you should ask yourself which category types you will need.
What are the things you will most likely be searching for, later?

# Search Syntax

At this point, only the basic search syntax will be presented.
More complex examples will follow [later](Search).
Reading about the [Jtag file syntax](Jtag-file-syntax) first may help you to understand the different search possibilites. 

Each search starts with the keyword `seach`.
A simple search for files tagged with "boring" will look as follows.
```
search tag boring
```

You can search in tags, title, description, categories.
The following example contains three searches, one for each of these.
```
search tag boring
search title "at the sea"
search description "with friends"
search category person:dad
```

You can name a search in order to reuse it in other searches.
Using `!` you can negate a (part of a) search. 
```
search named imagesWithoutDad
  ! category person:dad
```

With `reuse <searchName>` you refer (and reuse) an existing search and with `&&` (and), `||` (or) you combine searches logically (`!` binding stronger than `&&` binding stronger than `||`).
Parentheses allow you to override the binding order.

```
search 
  reuse imagesWithoutDad
    &&
  (
    title "at the sea"
      ||
    ! tag boring
  ) 
```
This search would be matched by an image if a) it does not have the category dad and b) either has "at the sea" in the title or does not have the tag "boring".

## Executing a search

After you have written down the search you place the cursor somewhere within the search and press `Alt-x`.
Alternatively, you open the context menu (right-click) and choose `Jtag search`. 

After executing the search, the search results are shown in the Search view.
In addition a browser is opened with a page showing all the images.
You can turn off this feature on the Jtag preference page.
Right-click in the Jtag editor, choose `Preferences...`.
This should open the root page, where you can uncheck the option `open browser for Jtag search results`.

The search results are grouped by jtag file (i.e. by folder). Double-clicking on an entry opens the file at the point where the image is described.
