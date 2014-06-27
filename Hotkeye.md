### Kouzla
* **Mirroring**
  * funguje stejně jako loop makro "cast mirror -> wait sec"
  * nepokouší se castit dyž už nejsou volný sloty + na začátku sleze z mounta
* **Naturesking**
  * to samý jen naturesky, ale vymyslel sem tomu hustej název
* **Spells**
  * FB, Blesk, KVF, Energy Bolt, masska
    * normálně kouzla v loopu, na začátku zruší předchozí targety, aby to náhodou nepálilo jinam než má
    * neměly by se zasekávat při "Your concentration blabla" + by se to mohlo vypínat po zabití targetu
  * HealPet
    * přes "-setpet" nastavit peta, ivmkuje to + dyž je potřeba tak hodí cure
  * Invisibility
    * invisne a proklikne war
* **Spells, Heal/Cure self**
  * místo trapnýho Cure to používá Mass Cure
* **Evasion**
  * nahazuje samo dokola Evasion
* **Honor, Primary/Secondary ability**
  * ...

### Targetování/Peti
* **Targeting**
  * stejný jak target closest cokoliv, ale netargetuje sumony
    * daemon, nature's fury, wraith form mirory, summony golema
  * Grey = šedý, Red/Enemy = červený + oranžový (z enemy), Non-Friendly = šedý + červený + oranžový
* **Attack Last**
  * attack na last target, blokuje pokus o útok na něco co dalo blood oath + na friendly moby
* **Pets**
  * příkazy pro pety - neruší rozjetý makra -> de mirrorovat a dávat allkill last target zároveň
  * v Config Agentovi dou tydle příkazy "přeložit"
    * (napsat si tam cokoliv - třeba "ujeb ho" místo "all kill")
      * bez diakritiky, spešl znaků a podobnej kravin (prostě a-Z + mezera)

### Ostatní
* **DF/Neira**
  * řeže kosti co hází DF/Neira, v Config Agentovi se nastaví čim (*BoneCarver*)
* **Grab**
  * .grab, nezruší makra
* **LegendaryPickaxe**
  * kopne to ench krumpem (nastavenym přes Config Agenta) mrtvolu mentála v okolí
* **Use AntiDmg/Spell Ball**
  * sní pikantní/česnekovou kuličku
* **Drink LifeSaving Potion**
  * vychlastá revitku, když ju nenajde, tak zkusí najít na zemi healing orb nebo vychlastá gh/gc
* **UseKey** (*-key*), **Bandage Target** (*-heal*), **Dress** (*-dress*), **Cleaner** (*-clean*), **SetPet** (*-setpet*), **SOS** (*-sos*), **Loot** (*-loot*), **Fishing** (*-fish*)