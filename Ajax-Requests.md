# What the application sends

First off all you need to know next.

The Application contains two ajax request:

* [Action request](#action-request)

* [Upload file request](#upload-file-request)

## Action request

The Action request include several [[action types|Ajax Action Types]].

This property [[Configuration.actionRequest|Configuration]] keeps url to the server action handler.

The Action request have following struct:

| Property | Description |
|----------|-------------|
| type | This is an action identifier. All the action identifiers you can find [[here.|Ajax Action Types]] |
| type dependent properties | Properties that depend on what type of action is specified. |

In general, ajax request data look like this [json]:

```
{
   "type": "struct" // <- this is 'type' parameter which determines what action to execute on the server
   ... : other data // <-  this is type dependent properties
}
```

Base ajax settings for action request:

| RequestType | ContentType | DataType | 
|---|---|---|
| POST| application/json charset=utf-8 | json |

Let's go through specific types of actions:

* [Load info about file system](#load-info-about-file-system)

* [Delete files](#delete-files)

* [Rename files](#rename-files)

* [Copy files](#copy-files)

* [Move files](#move-files)

* [Create folder](#create-folder)

### Load info about file system

This action performs an ajax request to retrieve data about the file system in the specified folder.

The Action struct:

| Property | Value | Description |
|----------|-------|-------------|
| type | struct | See above. |
| path | /folder/path | The path to the folder on the server which you want to explore. |

Json: 

```
{
   "type": "struct"
   "path": "/images"
}
```

### Delete files

This action performs an ajax request to delete selected files or folders.

The Action struct:

| Property | Value | Description |
|----------|-------|-------------|
| type | delete | See above. |
| path | /folder/path | The path to the folder on the server which contains file or folders what you want to delete. |
| targets | [TargetInfo]() array | The array with file and folder names to delete. |

Json: 

```
{
   "type": "delete"
   "path": "/images/01092017"
   "targets": [
        { 
           "name": "img03232.jpg",
           "isFile": true
        },
        { 
           "name": "img33123.jpg",
           "isFile": true
        },
        { 
           "name": "tmp",
           "isFile": false
        }
        ...
   ]
}
```

### Rename files

This action performs an ajax request to rename selected files or folders.

The Action struct:

| Property | Value | Description |
|----------|-------|-------------|
| type | delete | See above. |
| path | /folder/path | The path to the folder on the server which contains file or folders what you want to delete. |
| targets | [TargetInfo]() array | The array with file and folder names to delete. |

Json: 

```
{
   "type": "delete"
   "path": "/images/01092017"
   "targets": [
        { 
           "name": "img03232.jpg",
           "isFile": true
        },
        { 
           "name": "img33123.jpg",
           "isFile": true
        },
        { 
           "name": "tmp",
           "isFile": false
        }
        ...
   ]
}
```

## Upload Request