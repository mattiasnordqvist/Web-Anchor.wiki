This section describes how to create a new release of web anchor. I seem to forget in between runs...

1. First. open upp appveyor.yml and increase version number to desired value. Push.
2. [Create a new release](https://github.com/mattiasnordqvist/Web-Anchor/releases/new).  
2a. Enter the version number you entered in appveyor. To find build number I guess you have to check what appveyor just created when you pushed your change in appveyor.yml, and add 1 (one).  
2b. In description, create a reference to each issue labeled with v.next, and maybe describe any breaking changes.  
3. Verify that nuget package was published  
4. Remove v.next label and add released label to those issues mentioned in 2b and close them with a comment on in which version they were released.