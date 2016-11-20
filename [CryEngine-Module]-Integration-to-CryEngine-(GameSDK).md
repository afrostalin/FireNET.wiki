# Preparation

* **Go to** `FireNET/src/modules/cryengine/includes` **and copy files from folder to** `CryEngine/Code/SDKs/FireNET` **folder (you need create it)**

* **Go to** `CryEngine/Code/GameSDK/GameDll/` **and open** `wscript` **(e.g. with Notepad++)**

* **Update includes to** `[ '.',  Path('Code/CryEngine/CryAction'), Path('Code/SDKs/FireNET'),],`

* **Go to CryEngine folder and start** `cry_waf.exe` **Regenerate uber files and solution**

# GameStartup.cpp

* **Open** `CryEngine.sln` **and go to** `Startup Files` **Open** `GameStartup.cpp`

* **Add FireNET include**
```
// FireNET module loader
#include <FireNET_impl.h>
```

* **Find** `int CGameStartup::Run( const char * autoStartLevelName )` **function**

* **Replace** `gEnv->pConsole->ExecuteString("exec server.cfg");` **to** 
```
#if defined(DEDICATED_SERVER)
	gEnv->pConsole->ExecuteString("exec server.cfg");
#else
	gEnv->pConsole->ExecuteString("exec client.cfg");
#endif
```

# Game.cpp

* **Go to** `GameFiles` **and open** `Game.cpp`

* **Add FireNET include**
```
// FireNET module loader
#include <FireNET_impl.h>
```

* **Find** `bool CGame::Init(IGameFramework* pFramework)` **function**

* **Add after** `InlineInitializationProcessing("CGame::Init");` **this lines :**
```
// FireNET loader
FireNET::InitFireNETModule();
```

* **Find** `void CGame::RegisterGameFlowNodes()` **function**

* **Add after** `CAutoRegFlowNodeBase* pFactory = CAutoRegFlowNodeBase::m_pFirst;` **this lines :** 
```
// FireNET loader
FireNET::RegisterFlowNodes();
```

# EquipmentLoadout.h + EquipmentLoadout.cpp

* **Go to** `Multiplayer/GameRules` **and open** `EquipmentLoadout.h`

* **Find** `int  GetItemIndexFromName(const char *name);` 

* **Add new function after it :** 
```
// Get model index for FireNET loadout
uint8 GetModelIndexFromName(const char* name);
```

* **Open** `EquipmentLoadout.cpp`

* **Add FireNET include**

```
// FireNET module loader
#include <FireNET_impl.h>
```

* **Find** `void CEquipmentLoadout::SvSetClientLoadout(int channelId, const CGameRules::EquipmentLoadoutParams &params)` function

* Replace code to : 
```
void CEquipmentLoadout::SvSetClientLoadout(int channelId, const CGameRules::EquipmentLoadoutParams &params)
{
	SClientEquipmentPackage &package = m_clientLoadouts[channelId];
	package.m_flags |= (ELOF_HAS_CHANGED|ELOF_HAS_BEEN_SET_ON_SERVER);

	memcpy( (void*)package.m_contents, (void*)params.m_contents, sizeof(package.m_contents));
	package.m_weaponAttachmentFlags = params.m_weaponAttachmentFlags; 
	package.m_loadoutIdx = params.m_loadoutIndex;

	// Load FireNET loadout for player
	auto pLobby = g_pGame->GetGameLobby();
	if (pLobby)
	{
		int firenet_uid = pLobby->GetFireNETuid(channelId);

		if (firenet_uid > 0)
		{
			auto m_Profile = gFireNET->GetProfile(firenet_uid);
			if (m_Profile)
			{
				const char* fileModel = m_Profile->fileModel;			
				CryLog(TITLE "Actor model (%s)", fileModel);

			    uint8 index = GetModelIndexFromName(fileModel);
				CryLog(TITLE "Model index (%d)", index);

				package.m_modelIndex = index;
			}
			else
			{
				CryWarning(VALIDATOR_MODULE_GAME, VALIDATOR_ERROR, TITLE "Set client loadout failed. Can't get profile");
				package.m_modelIndex = params.m_modelIndex;
			}
		}
		else
		{
			CryWarning(VALIDATOR_MODULE_GAME, VALIDATOR_ERROR, TITLE "Set client loadout failed. uid <= 0");
			package.m_modelIndex = params.m_modelIndex;
		}
	}
	else
	{
		CryWarning(VALIDATOR_MODULE_GAME, VALIDATOR_ERROR, TITLE "Set client loadout failed. Can't get game lobby");
		package.m_modelIndex = params.m_modelIndex;
	}
}
```

# GameUserPackets.h

# SessionNames.h

# GameLobby.h + GameLobby.cpp
