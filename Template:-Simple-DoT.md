Add the below code to a new .cpp file. (to be finished later)

```
// In src/scripts/statuseffect/arc/StatusEffectTemplate.cpp

#include <Action/Action.h>
#include <Actor/Chara.h>
#include <Script/NativeScriptApi.h>
#include <ScriptObject.h>
#include <StatusEffect/StatusEffect.h>
#include <spdlog/spdlog.h>
#include <Network/Util/PacketUtil.h>

// Include necessary namespaces
using namespace Sapphire;
using namespace Sapphire::Common; // For Common enums and types
using namespace Sapphire::World::Action;
using namespace Sapphire::Entity;

// Template for creating new DoT Status Effects
class StatusEffectTemplate : public ScriptAPI::StatusEffectScript
{
public:
    // Replace `TEMPLATE_ID` with the unique ID for your status effect
    StatusEffectTemplate() : ScriptAPI::StatusEffectScript(TEMPLATE_ID) {}

    // Define the potency of the status effect
    static constexpr uint32_t Potency = TEMPLATE_POTENCY; // e.g., 40

    // Called when the status effect is applied
    void onApply(Entity::Chara& actor) override
    {
        spdlog::debug("Template DoT applied to target ID {}", actor.getId());
        // Add any additional actions needed on apply
    }

    // Called every tick (e.g., every 3 seconds)
    void onTick(Entity::Chara& actor) override
    {
        // Ensure the actor is alive
        if (!actor.isAlive())
            return;

        // Get the status effect instance
        auto statusEffect = actor.getStatusEffectById(TEMPLATE_ID);
        if (!statusEffect)
            return;

        // Get the source actor who applied the status effect
        auto pSource = statusEffect->getSrcActor();
        if (!pSource)
            return;

        spdlog::debug("Template DoT tick for target ID {}", actor.getId());

        // Create an Action object to calculate damage
        Action action(pSource, TEMPLATE_ID, 0); // Adjust Action ID and request ID if necessary

        // Calculate damage using the action's calcDamage method
        auto dmgPair = action.calcDamage(Potency);

        // dmgPair.first is the damage amount
        uint32_t damage = dmgPair.first;
        CalcResultType hitType = dmgPair.second;

        // Apply damage to the actor
        actor.takeDamage(damage);

        // Update the HUD to reflect the damage
        Sapphire::Network::Util::Packet::sendHudParam(actor);

        // Establish aggro if damage was dealt
        if (damage > 0)
        {
            actor.onActionHostile(pSource);
        }

        // Add any additional tick behaviors here
    }

    // Called when the status effect is removed or expires
    void onExpire(Entity::Chara& actor) override
    {
        spdlog::debug("Template DoT expired on target ID {}", actor.getId());
        // Add any additional actions needed on expire
    }

private:
    // Add any private members or helper functions here
};

// Replace `StatusEffectTemplate` with a unique class name for each new status effect
EXPOSE_SCRIPT(StatusEffectTemplate);
```