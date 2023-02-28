## Implement the IOYK-EZ.cs into your Visual Studio C# Project.

### Then you can call,

### `Ez.Run.Encrypt("YourFile","NewFile");`

### `Ez.Run.Decrypt("YourFile", "KeyFile", "IVFile");`

You will need to change the location Ez saves the Key/IV else it will try to place in your applications BaseDomain/KeyStorage/ Directory.
If you do not change it, you will need to create the folder.

This is intended to be basic. It saves the Key/IV each into a separate txt file, you can then use each for decryption. 

You could then secure the Key/IV through many other means after and or during the process if you modify it.

Enjoy :)