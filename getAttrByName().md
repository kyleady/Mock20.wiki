Functions just like [getAttrByName()](https://wiki.roll20.net/API:Objects#getAttrByName.28character_id.2C_attribute_name.2C_value_type.29).

To simulate "using the default value from the character sheet if the attribute is not present", Mock20 will default to the character sheet from `MOCK20getCharacterSheet()`.

For example
```
var characterSheet = MOCK20getCharacterSheet();
var attribute = createObj('attribute', {
  _characterid: characterSheet.id
  name: 'Strength',
  current: '10',
  max: '10'
});
var character = createObj('character');
var character2 = createObj('character');
var attribute2 = createObj('attribute', {
  _characterid: character2.id
  name: 'Strength',
  current: '15',
  max: '15'
});

log(getAttrByName(character.id, 'Strength') == '10');
log(getAttrByName(character2.id, 'Strength') == '15');
```