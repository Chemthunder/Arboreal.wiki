Arboreal contains a few utility classes for more general use-cases.

ItemUtil
- createStackWithComponent (ItemConvertible, ComponentType, Value) : Creates an ItemStack with the given ComponentType and Value applied.
- key (ItemConvertible | Identifier) : Creates a RegistryKey<Item> based on the given inputs.
- createBasicAttributes (Float, Float) : Creates an AttributeModifiersComponent utilizing attack damage and attack speed respectively.
- getHotbarItems (LivingEntity) : Gets all items within a LivingEntity’s hotbar.
- createItemBarStep (Integer, Integer) : Creates the needed value for an item bar’s step utilizing progress and the max value respectively.

WorldUtil
- getNearbyEntities (World, BlockPos, Integer, Class, ? | Predicate) : Uses the given values to get all Entities in a given radius around a BlockPos.
- grantCriterion (TickCriterion, Entity) : Grants a given TickCriterion to a given Entity.
- toBlockPos (Vec3d) : Converts a Vec3d to a BlockPos.Mutable.
- playClientSound (SoundEvent, Float, Float, PlayerEntity) : Plays a sound to the given PlayerEntity’s client.
- spawnTrackingParticles (World, ParticleEffect, Vec3d, Vec3d, Double, Integer, Double) : ???
- getEntityRaycast