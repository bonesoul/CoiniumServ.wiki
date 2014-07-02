This document covers the instructions for building CoiniumServ.

## Compiling

You'll need a C# compiler. Use either [Microsoft Visual Studio](http://www.microsoft.com/visualstudio/en-us/products), [Mono](http://www.go-mono.com/) or [MonoDevelop](http://monodevelop.com/Download). If you can't figure it out with that, we're not likely to help unless it's an error in the build files.

### Windows
* Install Visual Studio.
* Open [build/CoiniumServ.sln]() in Visual Studio.
* Build the project using menu; ~ Build / Build Solution (F6).
* Run the project using menu; ~ Debug / Start Without Debugging (F5).
* You can find the CoiniumServ executable in bin/.

### Linux

You can build and run CoiniumServ with [mono](http://www.go-mono.com).

#### Ubutu

You can simply use our ubuntu installer script;

```
wget -O - https://raw.githubusercontent.com/CoiniumServ/CoiniumServ/develop/assets/installer/ubuntu.sh | bash
```

Alternatively you can  follow these steps manually;

```
sudo apt-get install git-core mono-complete
git clone https://github.com/CoiniumServ/CoiniumServ.git
cd CoiniumServ
git submodule init
git submodule update
cd build
./build-mono.sh 
cd ..
cd /bin/Release
./CoiniumServ.exe
```

##### How can I monitor the process and keep it running?

You can use [supervisor](http://supervisord.org/) for that.

##### Errors

###### Nuget: Error getting response stream (Write: The authentication or decryption has failed.): SendFailure
You have to fix [your](http://stackoverflow.com/questions/15181888/nuget-on-linux-error-getting-response-stream/16589218#16589218) [certificates](http://stackoverflow.com/questions/10781279/c-sharp-the-authentication-or-decryption-has-failed-error-while-using-twitt/11451213#11451213).

###### Nuget: “Could not load type ‘NuGet.Commands.ProjectFactory’ from assembly ‘NuGet, Version=2.0.30619.9000, Culture=neutral, PublicKeyToken=null’.”
Check [this](https://github.com/CoiniumServ/CoiniumServ/issues/211) and [this](https://github.com/CoiniumServ/CoiniumServ/issues/32) for solution.