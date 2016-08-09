* **Mapy pokladů/SOS zprávy**
  * ukazuje to pozice map + šipku přesně na místo kde je potřeba kopat + [index dané pozice](https://github.com/jaryn-kubik/RazorEx/blob/master/RazorEx/treasure.cfg)
* **Ability monster**
  * vypisuje je to nad hlavou/vlevo na obrazovce v barvě, která de zvolit přes *Options, Search Exemption Hue*
* **Dress**
  * věc co se nepovedla nasadit se pokusí nasadit znova, funguje správně "*auto move conflicting items*"
  * dress-listy se jménem začínajícím na "_" (tzn. třeba "*_ikgun*") automaticky nasadí i dress-list pojmenovanej "*base*"
* **Filter**
  * filtruje systémový (ty šedý) hlášky [podle čísel](https://github.com/jaryn-kubik/RazorEx/blob/master/RazorEx/cliloc.txt?raw=true)
  * filter.cfg (přibalen v archivu) - každej řádek jedno číslo
  * v [Config Agentovi](https://github.com/jaryn-kubik/RazorEx/wiki/Config-Agent) se dá vypnout/zapnout
* **Loot Assist**
  * vypíše hlášku + pokusí se lootnout věci z mrtvoly, který se nastaví do souboru loot.cfg
  * lootbag rozlišuje podle barvy -> kdo měl potřebu to nějak obarvit, tak mu to nepofachá
  * loot.cfg (přibalen v archivu) - grafika;barva;cotomávypsat
    * grafika/barva se zjistí přes -info, barva 0xFFFF == jakákoliv barva
* po smrti se vypne běžící makro (většinou :p)
* Gift of Life 15sec před koncem vypíše, že brzo skončí
* vypisuje to nad hlavou co se má vepsat do AFK kontroly
* samo naklikává hudební nástroje při prvnim použití bard skillu (po restartu nebo po změně nástroje)
* klíče na draka ukazujou z jakýho sou dungu