Functions just like [getAttrByName()](https://wiki.roll20.net/API:Objects#getAttrByName.28character_id.2C_attribute_name.2C_value_type.29).

To simulate "using the default value from the character sheet if the attribute is not present", Mock20 will default to attributes with the id `'default_character_sheet'` if the attribute could not be found on a character.

For example
```
var attribute = createObj('attribute', {
  _characterid: 'default_character_sheet',
  name: 'Strength',
  current: '10',
  max: '10'
});
var character = createObj('character', {name: 'Character1'});
var character2 = createObj('character', {name: 'Character2'});
var attribute2 = createObj('attribute', {
  _characterid: character2.id
  name: 'Strength',
  current: '15',
  max: '15'
});

log(getAttrByName(character.id, 'Strength') == '10');
log(getAttrByName(character2.id, 'Strength') == '15');
```