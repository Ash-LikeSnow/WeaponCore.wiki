Vanilla replacers offer a way to customize the vanilla weapons themselves, in a WC format.  By default WC will replace vanilla weapons (by subtypeID) with very similar values to approximate the original capability/range/damage output.  If you are setting up a world, do not use more than one replacer.

If you choose to make your own, keep the following in mind:

- It must have "WCVanilla" in either the mod folder path OR the friendly name you can customize via steam.  It can be anywhere (prefix, suffix, middle, etc) in the path or name.  You can also put an empty text file in \Data\ and name it WCVanilla.txt

- It must have all of the vanilla blocks at a baseline- WC will not fill in any gaps if you don't provide a weapon def for one of the vanilla blocks in your replacer.
