* Go to `FireNET\3rd\bin\windows\integrators\cryengine\cryengine_integrator` and copy `PluginLoader` folder

![](https://pp.vk.me/c626219/v626219053/34a97/tLbGnowECek.jpg)

* Go to `CRYENGINE\Code\GameSDK\GameDll` and paste this folder

![](https://pp.vk.me/c626431/v626431187/2dc3f/7G-Ak2szLtI.jpg)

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

* Find void `CGame::RegisterGameFlownodes()` functions add add `pPluginLoader->pRegisterFlowNodes();`

![](https://pp.vk.me/c626431/v626431187/2dc6b/Y_ZOdaaCQaU.jpg)

* Rebuild your CryGameSDK project

* Go to `FireNET\3rd\bin\windows\integrators\cryengine\cryengine_integrator\CryEngineFix` and copy with replace all dlls to `CryEngine\bin\win_x64` folder

![](https://pp.vk.me/c626219/v626219053/34aa0/K1AuVJv07XI.jpg)

* Go to `FireNET\bin\WIN64\_modules\cryengine\release` and copy Online.dll to you bin folder (example GameSDK/bin/win_x64)

![](https://pp.vk.me/c626431/v626431187/2dc80/oO9SfpG5unk.jpg)

* Now you can start CryEngine and use all functions from this module

