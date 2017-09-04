# Configuration

This page describe configuration of this app.

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| rootFolder | string | Yes | The user can not access the directories higher than this. |
| actionRequest | string | Yes | The url to the main ajax action handler on the server side. |
| uploadRequest | string | No | The url to the upload handler in the server side. |
| xhrBeforeSend | function(XMLHttpRequest) | No | The function which will be invoked before the ajax request sends. |
| selectCallback | function(string[]) | No | The callback function which will be invoked when user click on the 'Select' button. The parameter is a string array which contains selected file names. |
| dataService | f14.Data.IDataService | No (Has a default value.) | A service that implements basic user actions, such as downloading files, deleting, renaming, etc. |
| actionButtons | f14.Models.ActionButtonInfo[] | No | Contains all action button and can be used to the add custom buttons. |
| allowShortcuts | boolean | No | Allows to use keyboard for the shortcuts. (Not implemented yet) |
| uploadFileFilter | string | No | The file filter for uploaded files. |
| DEBUG | boolean | No | Trun on\off debug mode. |