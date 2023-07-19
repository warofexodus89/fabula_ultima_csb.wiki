# Preface

This part of the tutorial assumes you've already imported the templates. If you have not done so, please refer to the [read me](https://github.com/warofexodus89/fabula_ultima_csb/tree/main#readme) for more instructions on how to perform the import.

## 1. Creating an armor

To get things started, you will want to create an armor with actual attributes in Foundry. 

![image](https://github.com/warofexodus89/fabula_ultima_csb/assets/4443200/b62b4354-a274-43d5-802d-918794bb5020)

Here are some important fields (with the respective **component key**) you will want to take note off:

- **Equipped?** - _is_equipped_
- **Base def**(if martial)/**Bonus def** - _armor_mod_
- **Mdef** - _magic_defense_mod_
- **Bonus HP** - _bonus_hp_
- **Bonus MP** - _bonus_mp_
- **Bonus IP** - _bonus_ip_
- **Initiative Bonus** - _initiative_bonus_

Other effects, attributes and modifiers are not tracked and will have be noted separately in your game.

When you equip an armor or accessory, these are the main attributes CSB will check and modify. Do note that you can also find the component key by clicking on the respective fields in "__Armor_" and "__Accessory_" template

**Note:** "Make item unique ensures" checkbox that your user does not accidentally add more than 1 instance of the gear into their character sheet.

## 2. Adding item attributes

Once you have created your gear, it's time to add item attributes so that CSB can read it and apply changes to the character sheet.

![image](https://github.com/warofexodus89/fabula_ultima_csb/assets/4443200/eb27a2b8-48d1-4e88-8976-af1d61146463)

## 3. The 'Configure modifiers' window

![image](https://github.com/warofexodus89/fabula_ultima_csb/assets/4443200/7e6d7d46-b8cd-4cf0-abfd-c820ee98cb9f)

It is an array of elements with each element containing four properties.

* **Prior.:** Corresponds to the loading priority order
* **Key:** Refers to the key of the element to modify on the **character sheet**
* **Op.:** Indicates which operator to use
* **Value formula:** Represents the formula that will be evaluated

By default these are the keys for the respective character sheet attributes.

![image](https://github.com/warofexodus89/fabula_ultima_csb/assets/4443200/3600cc2a-659b-4c62-80e7-05365b527638)

You can once again find the component keys by clicking on the respective fields at "__Fabula Ultima PC template_" .

'_is_equipped_' is set as a condition so that the attribute bonuses only apply if the **Equipped** checkbox is ticked on the item sheet. 

### 3.1. Example

The Bone Armor is a martial armor that has base defense of 12 (martial armors has no bonus defense). Since it is heavy, it also gives a -3 penalty to initiative.

To make this item work you will add the following item attribute to the item sheet.

`total_mdef + ${is_equipped ? 12 : 0}$`

`total_init + ${is_equipped ? -3 : 0}$`

![image](https://github.com/warofexodus89/fabula_ultima_csb/assets/4443200/ad3d06f9-1057-461a-91df-f7fcde2ebcd7)

## 4. Equipping gear

Once you have created your gear and added the item attributes, you can test it out by dragging it to a character sheet and equipping it!

https://github.com/warofexodus89/fabula_ultima_csb/assets/4443200/326eeac6-eb59-4ee0-9cbc-48a8d721a719

**Note:** It's good to note that gears dragged to the character sheet are personal (changes to the gear are not shared by other players wearing the same gear).

...And that's it! Just be careful with negative values as it might become an addition if you use a subtract operator with negative values.