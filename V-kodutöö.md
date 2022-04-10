Flutteri plugin ar_flutter_plugin augmenteeritud reaalsuse jaoks. Toetab ARKit IOS'i ja ARCore Androidi jaoks. Idee seisneb selles, et kui kaameraga osutatakse objektidele, tekib objektist 3D visuaal ning seda saab liigutada. Loogika: AR äpp kutsub esile plugina widgeti ja manageri (kas kuvada objekt lihtsalt ekraanile või saab ka seda liigutada, screenshot'tida). Widget seejärel kuvatakse (platform view), objektidega käsitlemine aga toimub läbi funktsiooni (platform channel).

Raske: 
* Leida õiget package'i, mida hoitakse "up to date", kuna enamus olid vanad. Google ARCore ei ole supporditud, guide's aegunud.

Kerge: 
* Mingi example view on leitav, kuid aegunud. 
