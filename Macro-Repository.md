# Macro Repository
* [Add Armor Set](#add-armor-set)
* [Add XP](#add-xp)
* [Timed Skill Increase Macro](#Timed-Skill-Increase-Macro)
* [EXPERIMENTAL - Weapon Length Toggle](#EXPERIMENTAL-Weapon-Length-Toggle)
## Add Armor Set
This macro adds the selected armor set to all target tokens.
```javascript
let armorVal = 1; //Enter Wanted AP.
//1 = Leather, 2 = Chain, 3 = Plate
 
let pack = game.packs.find(p => p.metadata.label == "Trappings")
if (armorVal > 0 && armorVal < 4) {
  let armorType = "";
  let ignore = "";
  switch (armorVal) {
    case 1:
      armorType = "softLeather";
      ignore = "Leather Jerkin"
      break;
    case 2:
      armorType = "mail";
      ignore = "Mail Shirt"
      break;
    case 3:
      armorType = "plate";
      ignore = "Open Plate Helm"
      break;
  }
 
  let addItem = async (target, armorList) => {
    for (const armor of armorList) {
      let junk = await target.actor.createOwnedItem(armor.data)
      console.log(`Added ${armor.data.name}`)
    }
  }
 
  pack.getContent().then(items => {
    let armorList = items.filter(i => i.type == "armour" && i.data.data.armorType.value == armorType && i.data.name != ignore)
    game.user.targets.forEach(target => {
      addItem(target, armorList);
    })
  })
}
```

***

## Add XP
Adds an amount of XP to all target tokens, outputting info to chat
```javascript
let XP = 58; //Enter Wanted XP.
game.user.targets.forEach(target => {
  console.log(target.actor.data.data.details.experience.total)
   target.actor.update({
      "data.details.experience.total": target.actor.data.data.details.experience.total + XP
    })
 
    let chatContent = `Adding ${XP} XP to ${target.data.name}. <hr> Total  XP:  
     ${target.actor.data.data.details.experience.total} -> ${target.actor.data.data.details.experience.total + XP} | Current XP: ${target.actor.data.data.details.experience.current} -> ${target.actor.data.data.details.experience.current + XP}`;
let chatData = {
      user: game.user._id,
      speaker: ChatMessage.getSpeaker(),
      content: chatContent
    };
    ChatMessage.create(chatData, {});  
console.log(target.actor.data.data.details.experience.total + XP)
  console.log(target.actor.data.data.details.experience.total)
})
```

***

## Timed Skill Increase Macro
Increases specified skill by 10, then resets after 10 rounds(36 seconds). This affects all targeted tokens.
Replace anything inside double brackets[[]], ex: [[Macro Name]] -> Blessing of Battle.
This macro requires the about-time module by tposney to function.
```javascript
let enabled = false;
let chatContent = ''
 
let disableMacro = (target) => {
  if (target.actor.data.flags.[[Macro Abbreviation]]Macro !== null && target.actor.data.flags.[[Macro Abbreviation]]Macro !== undefined) {
    chatContent = `[[Macro Effect - ex. Myrmidia's Blessing of Battle]] on ${target.data.name} has ended. <br> [[Characteristic]]:  
    ${target.actor.data.data.characteristics.[[characteristic]].initial} -> ${target.actor.data.flags.[[Macro Abbreviation]]Macro}`;
   let obj = {}
   obj['flags.[[Macro Abbreviation]]Macro'] = null;
   target.actor.update({
     "data.characteristics.ws.initial": target.actor.data.data.characteristics.[[characteristic]].initial - 10
   })
   target.actor.update(obj)
   this.data.name = "[[Macro Name]]"
   let chatData = {
     user: game.user._id,
     speaker: ChatMessage.getSpeaker(),
     content: chatContent
   };
   ChatMessage.create(chatData, {});
 }
}
 
game.user.targets.forEach(target => {
 if (target.actor.data.flags.[[Macro Abbreviation]]Macro !== null && target.actor.data.flags.[[Macro Abbreviation]]Macro !== undefined) {
   enabled = true;
 }
 if (!enabled) {
   chatContent = `Casting [[Macro Effect - ex. Myrmidia's Blessing of Battle]] on ${target.data.name} <br> [[Characteristic]]:
    ${target.actor.data.data.characteristics.[[characteristic]].initial} -> ${parseInt(target.actor.data.data.characteristics.[[characteristic]].initial + 10)}`;
    let obj = {}
    obj['flags.[[Macro Abbreviation]]Macro'] = target.actor.data.data.characteristics.[[characteristic]].initial;
    target.actor.update({
      "data.characteristics.[[characteristic]].initial": target.actor.data.data.characteristics.[[characteristic]].initial + 10
    })
    target.actor.update(obj)
    this.data.name = "[[Macro Name]] - A"
 
    game.Gametime.doIn(game.Gametime.DMf({
      seconds: 36
    }), disableMacro(target))
    let chatData = {
      user: game.user._id,
      speaker: ChatMessage.getSpeaker(),
      content: chatContent
    };
    ChatMessage.create(chatData, {});
  } else {
    disableMacro(target);
  }
})
```

***

## EXPERIMENTAL Weapon Length Toggle
Toggle -10 to WS, used for if a character is outranged and you're using the weapon length optional rule
```javascript
let enabled = false;
if (actor.data.flags.atBayMacro !== null && actor.data.flags.atBayMacro !== undefined) {
   enabled = true;
 }
 if (!enabled) {
this.data.name = "Kept at Bay!"
 this.data.img = "icons/svg/circle.svg"
 this.update({"data.name" : "Kept at Bay!"});
   let obj = {}
   obj['flags.atBayMacro'] = actor.data.data.characteristics.ws.initial;
  actor.update({
     "data.characteristics.ws.initial": actor.data.data.characteristics.ws.initial - 10
   })
  actor.update(obj)
} else {
 this.data.name = "Same Length!"
 this.data.img = "icons/svg/combat.svg"
 this.update({"data.name" : "Same Length!"});
let obj = {}
   obj['flags.atBayMacro'] = null;
  actor.update({
     "data.characteristics.ws.initial": actor.data.data.characteristics.ws.initial + 10
 })
  actor.update(obj)
}
```