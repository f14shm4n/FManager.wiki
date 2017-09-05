# Ajax Requests

The following requests this application sends. (See [Actions](#actions) section to read common info about actions.)

* [LoadFileSystemInfo](#loadfilesysteminfo)

* [RenameObjects](#renameobjects)

* [DeleteObjects](#deleteobjects)

* [MoveObjects](#moveobjects)

* [Upload](#upload)

## Actions

All following actions are sending to the one web-api address, with different **type-parameter** in the json request data.

Look like `localhost/file/manager/action` (POST) and with request data:
```
{
   "type": "struct" // <- this is 'type' parameter which determines what action to execute on the server
   ... : other data
}
```

All possible values of **type**s will be indicated in the corresponding sections and the following table ([AjaxActionTypes]()):

| Action type | Description |
|---|---|
| struct | Retrieves data about file system. |
| delete | Delete selected objects. |
| rename | Rename selected object. |
| move | Move selected objects. |
| copy | Copy selected objects. |
| create_folder| Create folder. |

For all action requests, the following rules apply:

| RequestType | ContentType | DataType | 
|---|---|---|
| POST| application/json charset=utf-8 | json |

### LoadFileSystemInfo

This action performs an ajax request to retrieve data about the file system in the specified folder.

Action type: **struct**

What are sends -> [FileSystemRequestData]().

What are expects -> [ResponseData with FileStructDataObject](https://github.com/f14shm4n/FManager/wiki/Ajax-Responses#filestructdataobject).

## Upload Request