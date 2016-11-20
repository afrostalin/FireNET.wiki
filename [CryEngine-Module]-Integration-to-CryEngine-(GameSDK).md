# Preparation

* **Go to** `FireNET/src/modules/cryengine/includes` **and copy files from folder to** `CryEngine/Code/SDKs/FireNET` **folder (you need create it)**

* **Go to** `CryEngine/Code/GameSDK/GameDll/` **and open** `wscript` **(e.g. with Notepad++)**

* **Update includes to** `[ '.',  Path('Code/CryEngine/CryAction'), Path('Code/SDKs/FireNET'),],`

* **Go to CryEngine folder and start** `cry_waf.exe` **Regenerate uber files and solution**

# GameStartup.cpp

* **Open** `CryEngine.sln` **and go to** `Startup Files` **Open** `GameStartup.cpp`

* **Add FireNET include**

`// FireNET module loader`

`#include <FireNET_impl.h>`

* **Find** `int CGameStartup::Run( const char * autoStartLevelName )` **function**

* **Replace** `gEnv->pConsole->ExecuteString("exec server.cfg");` **to** 

`#if defined(DEDICATED_SERVER)`

	gEnv->pConsole->ExecuteString("exec server.cfg");

`#else`

	gEnv->pConsole->ExecuteString("exec client.cfg");

`#endif`

# Game.cpp

* **Go to** `GameFiles` **and open** `Game.cpp`

* **Add FireNET include**

`// FireNET module loader`

`#include <FireNET_impl.h>`

* **Find** `bool CGame::Init(IGameFramework* pFramework)` **function**

* **Add after** `InlineInitializationProcessing("CGame::Init");` **this lines :**

`// FireNET loader`
`FireNET::InitFireNETModule();`

* **Find** `void CGame::RegisterGameFlowNodes()` **function**

* **Add after** `CAutoRegFlowNodeBase* pFactory = CAutoRegFlowNodeBase::m_pFirst;` **this lines :** 

`// FireNET loader`
`FireNET::RegisterFlowNodes();`

# EquipmentLoadout.h + EquipmentLoadout.cpp

# GameUserPackets.h

# SessionNames.h

# GameLobby.h + GameLobby.cpp
