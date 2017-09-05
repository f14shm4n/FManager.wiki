# Intro

This page describe the ajax response data which used by this app.

## How to read

[ResponseData](#responsedata) -> [DataObjects](#dataobjects) -> others -> [Samples](#samples)

## ResponseData

This is main class for the ajax response.

_Remember, all ajax responses must be a json data._

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| code | string | No | Http status code. (Simulation) |
| message | string | Yes if `isError = true` | Some message from the server or error message. |
| isError | bool | Yes | Indicates whether the request was successful or not. |
| errors | string[] | No | Array with multiple errors. |
| data | any ([see DataObjects](#dataobjects)) | Variable | Specific data object for each action. **(Described below)** |

## DataObjects

The data object is an object that is placed in [ResponseData.data](#responsedata) property.

This app using the following data object type:

* [FileStructDataObject](#filestructdataobject)

* [DeleteDataObject](#deletedataobject)

* [RenameDataObject](#renamedataobject)

### FileStructDataObject

This is data object class for ajax action - [LoadFileSystemInfo](https://github.com/f14shm4n/FManager/wiki/Ajax#loadfilesysteminfo).

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| folders | [FileSystemInfo[]]() | Yes | Must contains only folders info. |
| files | FileSystemInfo[] | Yes | Must contains only files info. |

### DeleteDataObject

This is data object class for ajax action - [DeleteObjects](https://github.com/f14shm4n/FManager/wiki/Ajax#deleteobjects).

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| affected | number | Yes | Tells about the number of affected items. |

### RenameDataObject

This is data object class for ajax action - [RenameObjects](https://github.com/f14shm4n/FManager/wiki/Ajax#renameobjects).

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| renames | [RenameFileInfo[]]() | Yes | Contains all renamed objects. |

## Samples

----