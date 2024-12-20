The code below can be used to script a simple Buff, in this case Bards' Raging Strikes


```
#include <Action/CommonAction.h> // Add entry for scripted status effect, for example: Raging_Strikes = 125,
#include <Actor/Player.h>
#include <Script/NativeScriptApi.h>
#include <ScriptObject.h>
#include <StatusEffect/StatusEffect.h>

using namespace Sapphire;
using namespace Sapphire::World::Action;

// Tooltip: Increases damage dealt by 20%

class StatusEffectRagingStrikes : public Sapphire::ScriptAPI::StatusEffectScript // Change StatusEffectRagingStrikes to the actual status effect name
{
public:
  StatusEffectRagingStrikes() : Sapphire::ScriptAPI::StatusEffectScript( 125 ) // Change StatusEffectRagingStrikes to the actual status effect name
  {
  }

  void onApply( Entity::Chara& actor ) override
  {
    if( auto status = actor.getStatusEffectById( Raging_Strikes ); status )
      status->setModifier( Common::ParamModifier::DamageDealtPercent, +20 );
  }
};

EXPOSE_SCRIPT( StatusEffectRagingStrikes ); // Change StatusEffectRagingStrikes to the actual status effect name
```