## PopUp Blocker

When testing web applications PopUps are an essential part. But for testing it might be necessary to automatically close certian popups off in order to enssure a good flow of the testexecution.
For this we have implemented a PopUp blocker.

In order to use it you need to provide a CSS selector of an element which would close the PopUp if clicked upon. Simply store this in the properties with a custom key. For example like this:
```
neodymium.popup.customPopUp = #myWindow
```

This will trigger an automatic search for this specific element. And it will be clicked as soon as it is found. The interval in which the search is triggerd can be configured with the `neodymium.popupInterval` property.