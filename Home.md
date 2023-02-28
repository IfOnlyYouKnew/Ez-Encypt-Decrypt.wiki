## Implement the IOYK-EZ.cs into your Visual Studio C# Project.

### Then you can call,

### `Ez.Run.Encrypt("YourFile","NewFile");`

### `Ez.Run.Decrypt("YourFile", "KeyFile", "IVFile");`

You will need to change the location Ez saves the Key/IV else it will try to place in your applications BaseDomain/KeyStorage/ Directory.
If you do not change it, you will need to create a folder.