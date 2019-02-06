# This page will describe what each Striger marking is and what function(s) they play

## Curly Brackets { & }
The Curly Brackets are used to define object contents. 
Example object:
```
object-name: {
    object contents
}
```

## Square Brackets [ & ]
The Square Brackets are used to define lists. Lists can consist of object and non-object contents, however it is most practical to make a list of objects, and the same type of object. List of Lists are possible so therefore mixed lists aren't completely necessary but are also possible.
Example list:
```
list-name: [
    object-name: {
        object contents
    }
    object-name: {
        object contents
    }
    object-name: {
        object contents
    }
    ...
]
```

Notice that the list doesn't make the use of commas in the case of an object list. This is because the ending braces are enough to delineate between each index.
Example of Mixed List:
```
list-name: [
    object-name: {
        object contents
    },example,
    object-name: {
        object contents
    }
    ...
]
```

Lists CAN'T contain properties, and examples of an **INVALID**
List could be:
```
list-name: [
    object-name: {
        object contents
    }, example <- no comma bore or after example will throw an error
    object-name: {
        object contents
    }
    ...
]
```
```
list-name: [
    object-name: {
        object contents
    }, user: example, <- Property, and list's themselves aren't objects, therefore this would throw an error
    object-name: {
        object contents
    }
    ...
]
```
```
list-name: [
    object-name: {
        object contents
    }
    object-name: {
        object contents
    }
    ...
  <- There is no closing square bracket so EVERYTHING below the starting bracket would be thought to be inside the list delineation and would likely throw an error except for specific circumstances
```

## Angle Brackets < & >
The Angle Brackets are used to define Flags and can incorporate Flag-posts
Flags are a method of defining a purpose to an object. 
**ONLY OBJECTS CAN HAVE FLAGS** And an example of an object flag is:
```
object-name: <Flag-info> {
    object-contents
}
```
```
user-story: <Employee> {
    story-contents
}
```

## Pipe/Guard-rail |
The Pipe/Guard-rail is used as a Flag-post in Striger. A Flag-pot allows you to specify multiple things separately inside of a flag. Example:
```
object-name: <Flag-info|More-Info> {
    object-contents
}
```
```
user-story: <Client|Employee> { <- This is an example where two roles share the same user-story object
    story-contents
}
```
Flags in conjunction with Flag-posts are useful and can allow the Striger Parser to add additional information about your project and its contents on the UI board.