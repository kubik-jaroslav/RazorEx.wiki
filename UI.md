* mělo by se schovávat/objevovat spolu s UO oknem
* mělo by jít se všim hejbat jak normálně v UO + zavírat pravym kliknutim (samozřejmě to nesmí bejt locknutý)
* mělo by to zobrazovat uo kurzory
* pozice se uloží jen při locknutí
* **-lock**
  * (od)lockne UI kraviny (krom statusů) -> de s tym hejbat
  * uloží pozice UI kravin
* **-chat**
  * zobrazí journal, co by měl vypisovat jen guild/party/global/ingame chat
  * hejbat/zavírat se dá jen přes vršek (část s nápisem "chat"), d-click na vršek mění okraje (kompaktní X ty se kterejma de měnit velikost)
  * v Config Agentovi de nastavit barva guild/party chatu
  * vlevo nahoře tlačítko vypne auto scroll -> dá se číst historie (bohužel nejde pak označovat text, ale lepší jak ananas v řiti)
  * linky by to mělo při poklíkání teoreticky samo odevřít default browserem (těžko říct s čim to fachá a s čim ne, odevírá to klient)
  * ! jména v party chatu to občas píše divně, server holt posílá bordel, nechce se mi to ladit
* **-skill názevskillu**
  * kompaktní skill ikonky
  * stačí i začatek názvu, třeba "-skill track" nebo "-skill lock"
  * "-skill" samotný (od)lockne skill ikonky aby s nima nešlo hejbat
  * kliknutí prostředním tlačítkem myši to danej skil použije rovnou na last target
  * ConfigAgent, SkillIconSize - možnost měnit velikost skill ikonek
* **-spell kruh číslo**
  * ikonky na kouzla, kruh/číslo (i pro necro, spellw, ...) se dá vzít ze spells.def v adresáři Razoru
  * kliknutí prostředním tlačítkem myši to zacastí na last target
  * ConfigAgent, SmallSpellIcon -> menší ikonky -> na notebooku se pod ingame okno vejdou tři :p
  * fachá i na ability ("-spell 100 0" a "-spell 100 1") a ostatní combat kraviny (lightning/momentum strike atd)
  * ability/combat kraviny - při úspěšnym použití "probliknou", aby bylo vidět, že to fachá :p
* **-status**
  * o něco menší statusbary... mělo by na to jít normálně házet target kouzlem třeba
  * u hráča - píše to přesný hodnoty hp/mana/stam, po d-clicku zobrazuje follower sloty, váhu, počet band
  * lidem v partě to zobrazuje i manu/stam
* **-buffbar**
  * info se zobrazí kliknutím na ikonku, čas do konce buffu to píše vedle ikonky
  * při d-clicku to mění směr (dolů vs doprava)
  * neskáče to tak debilně jak ten normální
  * zobrazuje i honor (resp. perfection), cons arma, silence, flames of revenge, blessed hammer, wandering plague
* **-radar**
  * po dclicku změní okraje aby se to dalo zvětšovat/zmenšovat
  * zobrazuje členy party
  * pravej klik -> de vybrat koho z party zaměřit a sledovat
  * lajny pro archeologii v Khaldunu/Fire (de vypnout v Config Agentovi)