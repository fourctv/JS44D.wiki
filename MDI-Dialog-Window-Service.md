The library includes a set of service classes that are used for opening movable windows, which can be modal or not.

Example:

![](https://i.gyazo.com/33013ddd7117b54f57a63dfecf57f2a0.gif)

The service is comprised of a provider class, **Modal**, and auxiliary classes **ModalConfig** and **ModalDialogInstance**.

# The Modal Class
**Modal** is the provider class one uses to open and start a Dialog Window. It uses a [*kendo-ui window*](https://docs.telerik.com/kendo-ui/controls/layout/window/overview) widget to build and control the dialog window.

Here is an example on how to use it:
```
import { ViewContainerRef } from '@angular/core';
import { Modal } from '../js44D/angular2-modal/providers/Modal';
import { LoginComponent } from '...';
...
   constructor (private modal: Modal, private hostViewRef: ViewContainerRef) {
...
        this.modal.openInside(<any>LoginComponent, this.hostViewRef, null, LoginComponent['dialogConfig'])
            .then((result) => {
                switch (result) {
                    case 'loggedin':
                        this.userHasLoggedIn();
                        break;
                
                    case 'signUp':
                        this.showSignUpDialog();
                        break;
                }
            });        
```

## Modal Class Functions
### open()
This function will open an independent Dialog Window, and it takes the following arguments:
- **componentType The angular Component Class to render as the Dialog Window contents.
- **parameters parameters to be passed to the dialog instance.
- **config A Modal Configuration object (see below).
- **allowMultiple indicates if multiple version of the same dialog are allowed; default is _false_.
- **dialogID a dialog identification token to control multiple occurrences.

The function will return a _Promise_, that caller can subscribe to and act upon when the Dialog Window closes.

### openInside()
### openDialog()
