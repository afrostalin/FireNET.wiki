* Go to `FireNET\3rd\bin\windows\integrators\cryengine\cryengine_integrator` and copy `PluginLoader` folder

![](https://pp.vk.me/c626219/v626219053/34ab7/b5eauVnTAp0.jpg)

* Go to `CRYENGINE\Code\GameSDK\GameDll` and paste this folder

![](https://pp.vk.me/c626219/v626219053/34acf/nXYwXdEqIgE.jpg)

* Open `gamedllsdk.waf_files`

![](https://pp.vk.me/c626431/v626431187/2dc46/qrKUxRNDu5o.jpg)

* Add `PluginLoader` files to `NoUberFile` category

![](https://pp.vk.me/c626431/v626431187/2dc4e/c3S2QvcYX04.jpg)

* Go to `CryEngine` root folder and start `cry_waf.exe`, regenerate uber files and solution

![](https://pp.vk.me/c626431/v626431187/2dc55/vD3clpNRR9k.jpg)


* Open CryEngine solution -> CryGameSDK project -> Game.cpp and add `PluginLoader.h` to includes

![](https://pp.vk.me/c626431/v626431187/2dc5c/JTo9ZuQBmJA.jpg)

* Find `bool CGame::Init(IGameFramework* pFramework)` function and add `pPluginLoader->LoadPlugin();`

![](https://pp.vk.me/c626431/v626431187/2dc63/5Cu4X7fUQHw.jpg)

* Find void `CGame::RegisterGameFlownodes()` function add add `pPluginLoader->pRegisterFlowNodes();`

![](https://pp.vk.me/c626431/v626431187/2dc6b/Y_ZOdaaCQaU.jpg)

* Find void `int CGameStartup::Run( const char * autoStartLevelName )` function add replace

`gEnv->pConsole->ExecuteString("exec autoexec.cfg");`

to

    #if defined(DEDICATED_SERVER)
	    gEnv->pConsole->ExecuteString("exec server.cfg");
    #else
	    gEnv->pConsole->ExecuteString("exec client.cfg");
    #endif


![](https://pp.vk.me/c626219/v626219053/34def/VkoRd9pj08I.jpg)

* Rebuild your CryGameSDK project

* Go to `FireNET\bin\WIN64\_modules\cryengine\release` and copy FireNET.dll to you bin folder (example GameSDK/bin/win_x64)

![](https://pp.vk.me/c626219/v626219053/34de6/CRcNSlm_u2E.jpg)

* Now you can start CryEngine and use all functions from this module

