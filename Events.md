Arboreal adds a few Events to turn what once was some annoying mixin work into simple tasks.

Client
- LeftClick (Invoked upon the client attacking.)
- ShouldRenderOutline (Invocation determines whether or not the Entity provided should have an outline, akin to the Glowing Status Effect.)
- UpdateRenderState (Invoked upon the LivingEntityRenderState being updated.)
- ApplyCustomHearts (Invocation supplies an Identifier for the InGameHud to retexture the health bar.)

Server
- ItemCallbacks (Contains several useful events, such as an InventoryTick that can be applied to any item, and a Tooltip supplier.)
- WorldInteractionCallbacks (Contains a few useful events primarily related to Entities taking damage.)
- MobEntityGetTarget (Invocation allows for the user to edit the target of a MobEntity.)