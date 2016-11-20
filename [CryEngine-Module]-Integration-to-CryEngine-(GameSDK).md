# For start

**This instruction help you to integrate FireNET module to CryEngine GameSDK project.**
**If you have clean game dll without any changes you can copy complete files from** `FireNET/tools/CryEngineFix` **and compile game dll.**
**If you have custom dll you need integrate FireNET manualy. See full instruction below**

# Preparation

* **Go to** `FireNET/src/modules/cryengine/includes` **and copy files from folder to** `CryEngine/Code/SDKs/FireNET` **folder (you need create it)**
* **Go to** `CryEngine/Code/GameSDK/GameDll/` **and open** `wscript` **(e.g. with Notepad++)**
* **Update includes to** `[ '.',  Path('Code/CryEngine/CryAction'), Path('Code/SDKs/FireNET'),],`
* **Go to CryEngine folder and start** `cry_waf.exe` **Regenerate uber files and solution**
* **Go to** `FireNET/tools/CryEngineFix` **and copy** `bin/win_x64` **and** `bin/win_x64_dedicated` **folder to your cryengine folder with replace all files**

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
* **Find** `void CEquipmentLoadout::SvSetClientLoadout(int channelId, const CGameRules::EquipmentLoadoutParams &params)` **function**
* **Replace code to :**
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
* **Find** `void CEquipmentLoadout::LoadDefaultEquipmentPackages()` **function**
* **Add in start function new code :** 
```
// Loading FireNET loadout
	CryLog(TITLE "Loading multiplayer loadout...");
	const char* m_FireNETLoadout = "Scripts/FireNET/MultiplayerLoadout.xml";
	XmlNodeRef loadoutRoot = gEnv->pSystem->LoadXmlFromFile(m_FireNETLoadout);
	if (loadoutRoot)
	{
		if (!stricmp(loadoutRoot->getTag(), "Loadout"))
		{
			int childCount = loadoutRoot->getChildCount();

			for (int i = 0; i < childCount; ++i)
			{
				XmlNodeRef childXml = loadoutRoot->getChild(i);
				const char *pTag = childXml->getTag();

				// Load characters
				if (!stricmp(pTag, "Character"))
				{
					const char* fileModel = childXml->getAttr("name");
					CryLog(TITLE "Add loadout character (%s)", fileModel);
					AddModel(fileModel);
				}

				if (!stricmp(pTag, "Weapon"))
				{
					const char* fileModel = childXml->getAttr("name");
					CryLog(TITLE "Add loadout weapon (%s)", fileModel);
				}		
			}

			CryLog(TITLE "Multiplayer loadout loaded. All (%d)", childCount);
		}
		else
		{
			CryWarning(VALIDATOR_MODULE_GAME, VALIDATOR_ERROR, TITLE "Failed load FireNET multiplayer loadout. Can't get <Loadout> tag (%s)", m_FireNETLoadout);
		}
	}
	else
	{
		CryWarning(VALIDATOR_MODULE_GAME, VALIDATOR_ERROR, TITLE "Failed load FireNET multiplayer loadout. Can't root (%s)", m_FireNETLoadout);
	}
```
* **Add new function realisation :**
```
// Get model index for FireNET loadout
uint8 CEquipmentLoadout::GetModelIndexFromName(const char * name)
{
	for (int i = 0; i < m_modelNames.size(); ++i)
	{
		if (!stricmp(m_modelNames[i].c_str(), name))
		{
			return (uint8)i;
		}
	}

	return MP_MODEL_INDEX_DEFAULT;
}
```
* **Update** `uint8 CEquipmentLoadout::AddModel( const char *pModelName )` **function :** 
```
uint8 CEquipmentLoadout::AddModel( const char *pModelName )
{
	uint8 index = MP_MODEL_INDEX_DEFAULT;
	int numKnownModels = m_modelNames.size();
	for (int i = 0; i < numKnownModels; ++ i)
	{
		if (!stricmp(m_modelNames[i].c_str(), pModelName))
		{
			index = (uint8)i;
			return index;
		}
	}
	if (index == MP_MODEL_INDEX_DEFAULT)
	{
#ifndef _RELEASE
		if (m_modelNames.size() == (MP_MODEL_INDEX_DEFAULT - 1))
		{
			CryFatalError("Too many player models");
		}
#endif
		m_modelNames.push_back(pModelName);
		index = m_modelNames.size() - 1;

		CryLog(TITLE "Add model (%s) with index (%d)", pModelName, index);
	}
	return index;
}
```

# GameUserPackets.h

* **Go to** `Multiplayer/Network/Lobby` **and open** `GameUserPackets.h`
* **Add new enum before** `eGUPD_End`
```
eGUPD_FireNET_SetUID,                             // Set FireNET profile uid for player

eGUPD_End
};
```

# SessionNames.h

* **Go to** `Multiplayer/Network/Lobby` **and open** `SessionNames.h`
* **Find** `SSessionName` **structure and add new parameter after** `CryUserID m_userId;`
```
// FireNET uid
uint32 m_firenet_uid;
```

# GameLobby.h + GameLobby.cpp

* **Go to** `Multiplayer/Network/Lobby` **and open** `GameLobby.h`
* **Find** `CryUserID GetUserIDFromChannelID(int channelId);` **function and add new function after it**
```
// Get FireNET uid by channel id
int GetFireNETuid(int channelId);
```
* **Open** `GameLobby.cpp`
* **Find** `void CGameLobby::EnterState(ELobbyState prevState, ELobbyState newState)` **function and add to end** `case eLS_JoinSession:` **this lines (before break) :** 
```
// FireNET send uid to server
if (!m_server)
{
     SendPacket(eGUPD_FireNET_SetUID);
}
```
* **Find** `void CGameLobby::SendPacket(GameUserPacketDefinitions packetType, SCryMatchMakingConnectionUID connectionUID /*=CryMatchMakingInvalidConnectionUID*/)` **function and add new case :** 
```
case eGUPD_FireNET_SetUID:
	{
		const uint32 MaxBufferSize = CryLobbyPacketHeaderSize + CryLobbyPacketConnectionUIDSize + CryLobbyPacketUINT32Size;

		if (packet.CreateWriteBuffer(MaxBufferSize))
		{
			uint32 firenetUID = 0;

			firenetUID = gFireNET->GetUID();

			CryLog(TITLE "Creating packet eGUPD_FireNET_SetUID. FireNET uid = %d", firenetUID);

			SCryMatchMakingConnectionUID localConnection;

			if (m_nameList.Size() > 0)
			{
				SSessionNames::SSessionName &localPlayer = m_nameList.m_sessionNames[0];
				localConnection = localPlayer.m_conId;
			}
			else
			{
				localConnection = CryMatchMakingInvalidConnectionUID;
			}

			packet.StartWrite(packetType, true);
			packet.WriteConnectionUID(localConnection);
			packet.WriteUINT32(firenetUID);
		}

		break;
	}
```
* **Find** `void CGameLobby::ReadPacket(SCryLobbyUserPacketData** ppPacketData)` **function and add new case :** 
```
// Read FireNET SetUID packet
	case eGUPD_FireNET_SetUID:
	{
		CryLog(TITLE "Reading eGUPD_FireNET_SetUID packet");

		auto conId = pPacket->ReadConnectionUID();
		uint32 firenetUID = pPacket->ReadUINT32();

		int playerIndex = m_nameList.Find(conId);
		if (playerIndex == SSessionNames::k_unableToFind)
		{
			CryWarning(VALIDATOR_MODULE_GAME, VALIDATOR_WARNING, TITLE "eGUPD_FireNET_SetUID Packet telling about player who doesn't exist yet, uid=%u", conId.m_uid);
			playerIndex = m_nameList.Insert(CryUserInvalidID, conId, "", NULL, false);
		}

		CryLog(TITLE "Connection uid = %d, profile uid = %d", conId.m_uid, firenetUID);
		m_nameList.m_sessionNames[playerIndex].m_firenet_uid = firenetUID;

		gFireNET->GetProfile(firenetUID);

		break;
	}
```
* **Add new function realisation**
```
// Get FireNET uid by channel id
int CGameLobby::GetFireNETuid(int channelId)
{
	int firenet_uid = 0;

	CryUserID playerId = GetUserIDFromChannelID(channelId);
	SSessionNames::SSessionName *pPlayer = m_nameList.GetSessionNameByUserId(playerId);

	if (pPlayer)
		firenet_uid = pPlayer->m_firenet_uid;

	CryLog(TITLE "Get FireNET uid by channel id (%d). FireNET uid = %d", channelId, firenet_uid);

	return firenet_uid;
}
```
# Finish

**Compile you game dll in** `gamesdk` **and** `gamesdk_server` **mode**