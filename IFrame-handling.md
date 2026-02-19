> <span style="font-size: 25px; color:red"><strong>The Neodymium documentation has been relocated. You can now find the complete documentation <a href="https://docs.xceptance.com/neodymium/">here</a>, and the specific IFrame Handling page <a href="https://docs.xceptance.com/neodymium/features/iframe-handling/">here</a>.</strong></span>

## iFrame handling

An iFrame is used to display a webpage within a webpage. Sometimes it is necessary to access the contained elements for test automation. To do so we have to switch frame. For Selenide the syntax looks like this.
```Java
switchTo().frame($("#frame"));
```

If you finished your work within the iFrame you need to switch back to the main frame to execute any actions there. You could do this with the function above or you can use the following. It will always bring you back to the main frame.
```Java
switchTo().defaultContent();
```
