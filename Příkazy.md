* **-dress**
  * targetnutou věc to nasadí, pokud v danym slotu něco je, tak se to svleče a hodí do báglu targetnutý věci
* **-hide**
  * "zneviditelní" targetnutou věc
* **-dye**
  * barvou první targetnutý věci obarví druhou targetnutou věc/peta (při targetu npc/hráče na mountovi bere/mění barvu mounta)
* **-resync**
  * vrátí zpátky věci pořešený přes _-hide_ a _-dye_ + celkově pokavaď se něco zasekne/jinak posere -> todle má šanci to spravit
* **-info**
  * vyhodí tabulku s vlastnostma targetutýho objektu, k ničemu, pro mě na testování .-)
* **-key**
  * použije klíč z báglu, když jich je víc použije postupně všechny (při každym puštění jeden)
    * + targetne dveře pokud u nějakejch stojíte a odevře je to
  * pokud není klíč použije to nezlomitelnej paklíč
  * pokud nejsou dveře, zmáčkne to nejbližší páčku
* **-heal**
  * bandí to target bez toho aby to podělávalo healing sebe
* **-props**
  * vypíše vlastnosti targetnutýho itemu
* **-blast**
  * naklikne Fire Blast (abi knížky z Fire)
* **-grab**
  * vypne/zapne [AutoGrab](https://github.com/jaryn-kubik/RazorEx/wiki/Config-Agent)
* **-healing**
  * vypne/zapne healing, nemusí se lezt do nastavení furt
* **-friendlyfire**
  * vypne/zapne [BlockFriendlyFire](https://github.com/jaryn-kubik/RazorEx/wiki/Config-Agent)
* **-ss**
  * použije abilitu spectral scimitaru
* **-bank**
  * použije bank krystal (u sebe/na zemi) pro otevření banky


### Přesouvání itemů
* **-backpack set**
  * zapamatuje si rozmístění věcí v backpacku
* **-backpack**
  * nahází je to tam kde byly
* **-clean**
  * uklízí bordel v báglu
  * prázdný bágly/regy do herbáře
  * prázdný flašky/medovina/smoke bomby/pet res/repairy do brašny
  * mapky do knížky
  * stříbro do knížky
  * gp do báglu co se nastaví (Agents, CleanerAgent, *GPBag*)
  * munici do toulce
  * dá dohromady kuličky (tzn z lootbagu do základního báglu, když sou vytažený)
  * kytky pro pety do plant bagu
  * trashuje žrádlo, iron ore, obyč logy/prkna, kosti, sand, zoogi kundus, šupiny, kůže
    * lze vypnout/zapnout v Agents, CleanerAgent (_CleanerResources, CleanerFood_)
  * trashuje talismany s bonusama menšíma než je hodnota nastavená v Config Agentovi (_CleanerTalismans_)
  * dává kraviny z fishingu do rybářskýho saku
  * rozbalí + uklídí do knížky sosky (musí se pustit dvakrát)
  * vyklidí obsah kostí (musí ale bejt odevřený)
  * Agents, CleanerAgent, CleanerRunics - trashuje to runiky krom nejlepších
  * Agents, CleanerAgent, CleanerSOS - trashuje obyč sosky, dává do knížky jen bílý
* **-move [_počet_]**
  * targetnou věc A a B -> přesune to všechny věci s grafikou A z kontejneru ve kterym je A do kontejneru B (taková zkratka na univerzální organizer)
* **-movec [_počet_]**
  * stejný jako _-move_, ale neignoruje barvu
* **-movee [_počet_]**
  * přesouvá jen except věci
* **-movene [_počet_]**
  * přesouvá jen neexcept věci
* u všech _move_ příkazů to bere parametr pro počet itemů -> _-move 5_ přesune jen 5 itemů

### Fishing
* **-sos**
  * loví dokud nevyloví truhlu
* **-loot**
  * polootí targetnutou truhlu, prožene to cleanerem (tzn regy, gp, ...)
  * hidne to všechny drahokamy a svitky
  * ConfigAgent, LootBigDiamonds -> bude lootit velký diamanty
* **-fish**
  * makro na loď na lovení prutem, po každym nahození zaútočí na nejbližší monstrum a pustí cleaner, popojíždí to
  * čeká to na hlášky, není tam pevná pauza x sekund -> fachá v lagách
  * tip: když se loví ze správnýho místa, tak zabitý monstra monstra loď neblokujou
  * ConfigAgent, FishingTracking - při zapnutí hází track na zvířata a když to náhodou najde sea horse, zapíše to do chat okna pozici
* **-sud**
  * otevřít rybářskej sak, stát u sudu, až pak todle napsat
    * -> začne vyklikávat akvarijní rybky a házet je do sudu
* **-sit**
  * hidne to všechny mrtvoly krakenů/leviathanů, water mentálů a sea serpent -> líp se lootí salti/sea teroři (netušim proč sem to pojmenoval zrovna "sit")

### SOS
* **-sosadd**
  * přidá do seznamu sosky v targetnutym pytlíku
* **-sosload**
  * je potřeba odevřít pytlíky s přidanejma soskama -> postupně zjistí pozice/facet všech sosek
* **-sosclear**
  * smaže seznam
* **-sosclean**
  * smaže ze seznamu neexistující sosky (je potřeba odevřít pytlíky s přidanejma soskama aby je to taky nesmazalo)
* **-sosstats**
  * vypíše kolik sosek kde je v seznamu
* **-sosexport**
  * do adresáře s razorem vytvoří soubor pro UOAM s pozicama všech sosek ze seznamu se známou pozicí
* **-sosnear**
  * odevře ze sosek co má hráč u sebe tu u které je nejblíž (musí bejt loadnutá v seznamu)
* **-sosget 0/1 x**
  * hodí do báglu x sosek který sou relativně blízko u sebe
  * začíná to brat od pozice 0,0 -> začne to soskama v levym hornim rohu, bere to dycky pak nejbližší od první nalezené, aby to prostě bylo nějak rozumně u sebe
  * x je maximální počet kterej to veme... bere to nejdál na nějak 750 políček nebo kolik sem tam nakonec dal, prostě aby to vzalo sosky u sebe, ale maximálně jich to veme x
  * 0 je pro trammel, 1 pro fell -> "-sosget 0 20" veme max 20 sosek z trammelu
  * zas je potřeba mít odevřený bágly se soskama