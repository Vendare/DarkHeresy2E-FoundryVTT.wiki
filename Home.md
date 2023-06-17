# How to create Roll Macros for DH2. (Version 4.2.6+)

The Dark Heresy 2E System contains a Macro Helper that can be accessed to create all the normal Interaction that can also be rolled from the Character Sheet. 

## Characteristic Check
`game.macro.rollTest("<charteristicname>");`

Examples\
`game.macro.rollTest("agility");`\
`game.macro.rollTest("ballisticSkill");`

## Skilltest
`game.macro.rollTest("<skillname>", "skill");`

Examples\
`game.macro.rollTest("dodge", "skill");`\
`game.macro.rollTest("athletics", "skill");`

### With Specialty
`game.macro.rollTest("<skillname>", "skill", "<specialty>");`

Examples\
`game.macro.rollTest("commenLore", "skill", "askellonSector");`\
`game.macro.rollTest("forbiddenLore", "skill", "theHorusHeresyAndTheLongWar");`

## Fear, Corruption & Trauma
`game.macro.rollTest("fear")`\
`game.macro.rollTest("trauma")`\
`game.macro.rollTest("malignancy")`\

## Attacks
Weapon Attacks and Psychic Powers can also be created via Drag and Drop

`game.macro.rollAttack("<item_name>", "item_type");`

Examples\
`game.macro.rollAttack("Psychic Bolt", "psychicPower");`\
`game.macro.rollAttack("Lasgun", "weapon");`


