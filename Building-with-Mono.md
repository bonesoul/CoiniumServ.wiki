## Coinium @Mono

`sudo apt-get install mono-complete`

`sudo apt-get install mono-develop`

* Get the mono-nuget addin: https://github.com/mrward/monodevelop-nuget-addin
* You can now build the project with MonoDevelop or using the console;

`xbuild build/CoiniumServ.sln`

### Error getting response stream (Write: The authentication or decryption has failed.): SendFailure

* Fix the certificates: 
* http://stackoverflow.com/questions/15181888/nuget-on-linux-error-getting-response-stream/16589218#16589218 * http://stackoverflow.com/questions/10781279/c-sharp-the-authentication-or-decryption-has-failed-error-while-using-twitt/11451213#11451213

### “Could not load type ‘NuGet.Commands.ProjectFactory’ from assembly ‘NuGet, Version=2.0.30619.9000, Culture=neutral, PublicKeyToken=null’.”
* http://monomvc.wordpress.com/2012/03/06/nuget-on-mono/#comment-43
* https://nuget.codeplex.com/workitem/1271

### Travis and mono
* http://stackoverflow.com/questions/16751772/how-do-i-use-travis-ci-with-c-sharp-or-f