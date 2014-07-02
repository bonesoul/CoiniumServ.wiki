### Misc

###### How can I monitor the process and keep it running?

You can use [supervisor](http://supervisord.org/) for that.

### Errors

###### Nuget: Error getting response stream (Write: The authentication or decryption has failed.): SendFailure
You have to fix [your](http://stackoverflow.com/questions/15181888/nuget-on-linux-error-getting-response-stream/16589218#16589218) [certificates](http://stackoverflow.com/questions/10781279/c-sharp-the-authentication-or-decryption-has-failed-error-while-using-twitt/11451213#11451213).

###### Nuget: “Could not load type ‘NuGet.Commands.ProjectFactory’ from assembly ‘NuGet, Version=2.0.30619.9000, Culture=neutral, PublicKeyToken=null’.”
Check [this](https://github.com/CoiniumServ/CoiniumServ/issues/211) and [this](https://github.com/CoiniumServ/CoiniumServ/issues/32) for solution.

### Development

###### So, how do I compile this badboy?

You'll need a C# compiler. Use either [Microsoft Visual Studio](http://www.microsoft.com/visualstudio/en-us/products) or [MonoDevelop](http://monodevelop.com/Download). If you can't figure it out with that, we're not likely to help unless it's an error in the build files.

###### I want to help the project - where should I start?

First off, read [this](/CoiniumServ/CoiniumServ/wiki/Developers), our [source code](/CoiniumServ/CoiniumServ/tree/develop/src) and [docs](/CoiniumServ/CoiniumServ/tree/develop/docs).

We will probably only consider adding collaborators to the repository if you exhibit reasonable knowledge and help out in a big way. You can send us *any* pull-requests if you're not a collaborator.

###### What should I work on?

Try to start something on your own by hacking around or talk to the people on IRC.

###### Okay, what needs to be done next?

At the time we don't have any specific to-do lists - we're just hacking around to get in-game. Best to just start on the [Issues page](/CoiniumServ/CoiniumServ/issues) and try to fix stuff.

###### I've found a bug / some feature is not working

Please report it on the [Issues page](/CoiniumServ/CoiniumServ/issues).

###### I've fixed a bug / got a new feature

Please send a pull-request so that we can merge your code. If you do not have a GitHub account, you should get one. If you can't or are too lazy to, we might push your code if you send us a patch or a pastebin. You're more likely to get pulled if you actually send us a pull-request, though.

###### I'm kinda new to git. Any guides?

Check [help.github.com](http://help.github.com). Also, Google and (primarily) [StackOverflow](http://stackoverflow.com/search) are your friends.

###### My old fork is borken! How do I fix it?

If you previously setup a remote upstream, just do:

```
git remote set-url upstream git://github.com/CoiniumServ/CoiniumServ.git
```
