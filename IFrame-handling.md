## IFrame handeling

An iframe is used to display a webpage within a webpage. Sometimes it is necessary to access elements within for testautmation. To do so we have to switch frame. For Selenide the syntax looks like this.

```java
switchTo().frame($("#frame"));
```

If you finished your work within the iframe and want to switch back to the mainframe. You could do this with the function above or you can use this:

```java
switchTo().defaultContent();
```

This will always bring you back to the mainframe.