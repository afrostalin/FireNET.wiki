* Go to FireNET/src/modules/cryengine/includes and copy files from folder to CryEngine/Code/SDKs/FireNET folder (you need create it)

* Go to CryEngine/Code/GameSDK/GameDll/ and open wscript (e.g. with Notepad++)

* Update includes to `[ '.',  Path('Code/CryEngine/CryAction'), Path('Code/SDKs/FireNET'),],`

* Go to CryEngine folder and start cry_waf.exe. Regenerate uber files and solution

* Open CryEngine.sln and go to "Startup Files". Open GameStartup.cpp

* Add FireNET include to GameStartup.cpp

`// FireNET module loader`

`#include <FireNET_impl.h>`

* Find `int CGameStartup::Run( const char * autoStartLevelName )` 

* Replace `gEnv->pConsole->ExecuteString("exec server.cfg");` to 

`#if defined(DEDICATED_SERVER)`

	gEnv->pConsole->ExecuteString("exec server.cfg");

`#else`

	gEnv->pConsole->ExecuteString("exec client.cfg");

`#endif`
