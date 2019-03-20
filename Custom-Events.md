JBU adds a bunch of custom events to bukkit. Check out the [Repo folder](src/jdz/bukkitUtils/components/events/custom) for an up to date list.

## Custom Interface
I've also written a custom abstract [Event](../../blob/master/src/jdz/bukkitUtils/components/events/Event.java) class, and [Cancellable](../../blob/master/src/jdz/bukkitUtils/components/events/Cancellable.java) and [Listener](https://github.com/Jonodonozym/JonosBukkitUtils/blob/master/src/jdz/bukkitUtils/components/events/Listener.java) interfaces. These extend the bukkit versions, providing the QOL methods:
- event.call()
- listener.registerEvents(plugin)
- cancellable.cancel()
- cancellable.isCancelled()

## Anvil Events
- [AnvilRenameEvent](../../blob/master/src/jdz/bukkitUtils/components/events/custom/AnvilRenameEvent.java), cancellable
- [AnvilRepairEvent](../../blob/master/src/jdz/bukkitUtils/components/events/custom/AnvilRepairEvent.java), cancellable

## Combat
These events will fire once per registered [CombatTimer](../../blob/master/src/jdz/bukkitUtils/components/CombatTimer.java). If you intend to do anything with these events, you will need to register a CombatTimer and check that the event timer is the same as yours.
- [CombatEnterEvent](../../blob/master/src/jdz/bukkitUtils/components/events/custom/CombatEnterEvent.java)
- [CombatLeaveEvent](../../blob/master/src/jdz/bukkitUtils/components/events/custom/CombatLeaveEvent.java) When a player's combat timer expires
- [CombatLogEvent](../../blob/master/src/jdz/bukkitUtils/components/events/custom/CombatLogEvent.java) When a player disconnects while in combat

## Misc
- [CropTrampleEvent](../../blob/master/src/jdz/bukkitUtils/components/events/custom/CropTrampleEvent.java), cancellable
- [PlayerDamagedByPlayerEvent](../../blob/master/src/jdz/bukkitUtils/components/events/custom/PlayerDamagedByPlayer.java), cancellable, child of EntityDamagedByEntityEvent
- [PotionDrinkEvent](../../blob/master/src/jdz/bukkitUtils/components/events/custom/PotionDrinkEvent.java), cancellable