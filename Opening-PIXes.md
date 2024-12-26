PixReader allows PIX image files to be opened in 3 ways:

* Directly opening the file
* From the app itself
* Drag and dropping the file on top of the app

But how does it go from a text file to an image? The answer lies with the [System.Drawing.Bitmap](https://learn.microsoft.com/en-us/dotnet/api/system.drawing.bitmap?view=windowsdesktop-9.0) class in C#.

