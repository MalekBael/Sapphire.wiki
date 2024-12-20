Copy the code block below in a new .cpp file. Make sure to also edit ```<Action/CommonAction.h>``` to include the new action (see below)


```
#include "spdlog/spdlog.h"
#include <Action/Action.h>
#include <Action/CommonAction.h> // Add entry for scripted skill, for example: HeavyShot = 97,
#include <Actor/Chara.h>
#include <Script/NativeScriptApi.h>
#include <ScriptObject.h>
#include <algorithm>
#include <iostream> // For debug logging, may not be needed(?)
#include <memory>
#include <vector>

using namespace Sapphire;
using namespace Sapphire::World::Action;
using namespace Sapphire::Entity;

// Replace `ActionID` with the corresponding action ID
class ActionTemplate : public Sapphire::ScriptAPI::ActionScript // Example class ActionHeavyShot : public Sapphire::ScriptAPI::ActionScript
{
public:
    // Constructor with the action ID
    ActionTemplate() : Sapphire::ScriptAPI::ActionScript( ActionID ) // Example ActionHeavyShot() : Sapphire::ScriptAPI::ActionScript( 97 )
    {
    }

    // Replace `ActionPotency` with the appropriate potency value
    static constexpr auto Potency = ActionPotency; // Example Potency = 150;

    void onExecute( Sapphire::World::Action::Action& action ) override
    {
        auto pSource = action.getSourceChara();
        auto pTarget = action.getHitChara();

        // Optional: Include any checks specific to your action
        if( !pSource || !pTarget )
            return;

        // Calculate damage
        auto dmg = action.calcDamage( Potency );
        action.getActionResultBuilder()->damage( pSource, pTarget, dmg.first, dmg.second );

        // Establish aggro if damage was dealt
        if( dmg.first > 0 )
        {
            pTarget->onActionHostile( pSource );
        }

        // Include any additional logic specific to your action here
        // For example, applying status effects, combo logic, etc.
    }
};

// Expose the script to the scripting engine
EXPOSE_SCRIPT( ActionTemplate ); // Example EXPOSE_SCRIPT( ActionHeavyShot );
```