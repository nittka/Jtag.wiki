There must be exactly one definition file.
I recommend placing it in the project root.
It contains the definitions of the categories you want to assign to your images.

The remarks regarding the [general syntax](General-syntax) apply.

# Category Definitions

Categories and tags are two ways for adding searchable labels to an image.
Whereas tags are more or less arbitrary words, categories have to be defined first.
You will get an error if the category is unknown.
A simple categories definition looks as follows:
```
categoriesFor occasion {
  birthday, vacation
}
```

`occasion` is the category type —  with respect to what characteristics you want to use to classify images.
`birthday` and `vacation` are the categories.

Category types and categories have a restricted syntax.
The only allowed characters are a-z, A-Z, underscore, minus and numbers.
The first character is a letter.
This restriction should not be problematic, because you give each category a short description, as shown later.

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

The second example shows that categories are allowed to have sub-categories. The main categories for `person` are `parents` and `children`.
`mom` and `dad` are sub-categories for `parents`.
The brackets make the structure explicit and the nesting need not stop at this level.
So, `daughter` could have further sub-categories.

Category type names and categories should be more or less self-explaining.
Otherwise, assigning them and searches will not be intuitive.
However, you *can* add (short) descriptions.
These will be shown when hovering over a category name, in the outline view, and in particular when using code completion.

```
categoriesFor status "work status of categorization" {
  done "finished",
  todo "something not finished" {
    titleMissing,
    categoriesIncomplete "something particular not finished"
  }
}
```

Before starting to go through your images and entering the metadata in earnest, you should ask yourself which category types you will be needing.
What are the things you will most likely be searching for, later?

## Category Uniqueness

Category type names must be unique.
Category names within a type must be unique as well.
```
//invalid
categoryFor person {
  myFamily {Peter, Paul},
  myWifesFamily {Peter, Mary}
}
```
This is invalid as there are two _Peter_ persons.
Such conflicts can easily be resolved, though.
```
//no duplicate names
categoryFor person {
  myFamily {Peter_S "Peter Smith", Paul},
  myWifesFamily {Peter_M "Peter Miller", Mary}
}
```
Use modifiers (and descriptions) to make sure you and other users know what a category means.
The descriptions are shown when hovering over a category and in the code completion proposals

Reusing category names *between* types is possible, but not recommended.
```
//OK, but...
categoryFor person{cool}
categoryFor place{cool}
```
Of course, this is different from a tag cool.
With a tag you will not be able to search for cool persons in particular, cool places would be among the matches.
All I am saying is: Know what you are doing.