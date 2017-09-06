## General

This is the a file manager\selector app.

Source lang: [Typescript](https://www.typescriptlang.org/)

CSS lang: [SASS](http://sass-lang.com/)

Dev tool: [Visual Studio Code](https://code.visualstudio.com/)

## Requirements

| Package | Version | How to get |
|---------|---|------------------|
| jquery | 1.9+ | At your discretion. From CDN, nmp, bower, etc... |
| f14-l10n | 1.0.0 | TODO |

## Installing:

1. Download zip or install from nmp|bower this app.

2. Create html file with the following content:

```
<!DOCTYPE html>
<html>

<head>
    <meta charset="utf-8">
    <!-- File manager styles -->
    <link rel="stylesheet" href="f14-fmanager/dist/css/styles.css" />

    <!-- Jquery here -->
    <script src="libs/jquery/jquery.js"></script>
    <!-- f14-l10n here -->
    <script src="libs/f14-l10n/dist/app.js"></script>

    <!-- Add file manager app after jquery and l10n -->
    <script src="f14-fmanager/dist/js/app.js"></script>
</head>

<body>
    <script type="text/javascript">
        // Setup file manager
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

Describes the app config, ajax requests, response data and etc.

* [[Configuration|Configuration]]

* [[Ajax|Ajax]]
