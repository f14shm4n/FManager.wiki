# Ajax Requests

The following requests can send this application.

* [Actions](#actions)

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

This action performs an ayax request to retrieve data about the file system in the specified folder.

| Action | RequestData | ResponseData |
|---|---|---|
| struct | [FileSystemRequestData]() | [ResponseData]() |

Sends the following data:

```
{
   "type" : "struct",
   "path" : "/directory/path"
}
```

Expects the following json data: 

```
{

}
```

## Upload Request