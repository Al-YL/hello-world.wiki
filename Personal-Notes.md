# Users (Country Code +86) enabling GitHub two-factor authentication (2FA) via SMS

* Open the Chrome DevTools/Google Developers: **Ctrl+Shift+I** (Windows) or **Cmd+Opt+I** (Mac)

* Paste that into Console:

`var option = new Option("China +86","+86");`

`option.selected = true;`

`document.getElementById('countrycode').options.add(option, 0);` 

