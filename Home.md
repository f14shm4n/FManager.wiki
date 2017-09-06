## General

This is the a file manager\selector app.

All supported features you can found [[here|App Features]]

## Requirements

The following packages are required.

| Package | Version | How to get |
|---------|---|------------------|
| jquery | 1.9+ | At your discretion. From CDN, nmp, bower, etc... |
| f14-l10n | 1.0.0 | TODO |

## Installing:

1. Download zip or install from nmp|bower this app.

2. Create **html** file with the following content (_note: this is only a sample_):

```
<!DOCTYPE html>
<html>

<head>
    <meta charset="utf-8">
    <!-- Add f14-fmanager styles -->
    <link rel="stylesheet" href="f14-fmanager/dist/css/styles.css" />

    <!-- Add Jquery here -->
    <script src="libs/jquery/jquery.js"></script>
    <!-- Add f14-l10n here -->
    <script src="libs/f14-l10n/dist/app.js"></script>

    <!-- Add file manager app after jquery and l10n -->
    <script src="f14-fmanager/dist/js/app.js"></script>
</head>

<body>
    <script type="text/javascript">
        // Create configuration. See: https://github.com/f14shm4n/FManager/wiki/Configuration
        var settings = {
            DEBUG: true,
            rootFolder: 'C:',
            selectCallback: function(files) {},
            actionRequest: 'action/url',
            uploadRequest: 'upload/url',
            xhrBeforeSend: xhr => {
                var token = $('input[name=__RequestVerificationToken]');
                if (token) {
                    xhr.setRequestHeader('RequestVerificationToken', token.val());
                }
            }
        };
        // Run file manager
        new f14.Tests.FManagerTest(settings);
    </script>
</body>

</html>
```

## How to use 

This section can be divided into several steps:

1. Setting up the [[Configuration|Configuration]]

2. Learn what the application sends, see [[Ajax Requests|Ajax Requests]]

3. Learn what the application expects from the server, see [[Ajax Responses|Ajax Responses]]

## For dev

Project features.

| Feature | Description |
|---------|-------------|
| Code | [Typescript](https://www.typescriptlang.org/) |
| CSS | [SASS](http://sass-lang.com/) |
| Dev tool | [Visual Studio Code](https://code.visualstudio.com/) |

**Warning:** _This project contains the npm **package.json** file where you can found packages in dependency  section, **but not all packages which I used in this project are listed there**._ 
