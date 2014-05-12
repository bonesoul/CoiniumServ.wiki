Quick guides for coinium on ubuntu;

`sudo apt-get install mono-complete`

`sudo apt-get install mono-develop`

* Get the mono-nuget addin: https://github.com/mrward/monodevelop-nuget-addin
* Fix the certificates: http://stackoverflow.com/questions/15181888/nuget-on-linux-error-getting-response-stream/16589218#16589218 or http://stackoverflow.com/questions/10781279/c-sharp-the-authentication-or-decryption-has-failed-error-while-using-twitt/11451213#11451213

You can now build the project with MonoDevelop or using the console;
xbuild build/CoiniumServ.sln