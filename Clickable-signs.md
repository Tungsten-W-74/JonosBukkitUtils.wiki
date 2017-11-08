# Clickable signs

Define clickable signs that do something when clicked (or placed) with ease.

Simply define a clickable sign by extending the **InteractableSign** class, filling in the **onInteract** method. Your new sign class must also use the @SignType annotation at the head to define the text that goes on the first line. It's constructor must also take in a block and sign instance e.g. 

    @SignType("Heal")
    public class HealSign extends InteractableSign {
        public HealSign(Block block, Sign sign) {
            // you can do pre-processing here for clicks
        }

This example processes signs with the text "[Heal]" on the first line.
 
Then, simply register the SignEventListener in your onEnable, passing in the sign classes as arguments e.g. new SignEventListener(plugin, HealSign.class, FlySign.class).
 
You can also use the @SignCreatePermission annotation right after the @SignType annotation to only let people place the clickable sign if they have a specific permission.

If you want the sign to fail creation or use, for example if one of the required lines is missing formatted incorrectly, you can throw an InvalidSignException(String message) in the constructor. This will prevent the sign from being placed or used.