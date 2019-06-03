# Proces izrade projekta po fazama


# Faza 1

## Kreiranje osnovnih delova programa

Kreirana klasa Engine(Engine.cpp i Engine.h namespace core) koja je zaduzena za glut i OpenGL inicijalizacije, takodje je kreiran i Test.cpp fajl koji sluzi za pokretanje programa.
U ovoj fazi program kreira prazan prozor bele pozadine.

### Izgled programa tokom ove faze

>![Faza 1 programa](https://github.com/MATF-RG18/RG146-vitez-reda-zmaja/blob/master/screenshots/Program_Stage1.png)

# Faza 2

### Koriscenje podataka o jednostavnijim objektima za njihov prikaz na ekranu
Kreirane klase RawModel(RawModel.cpp i RawModel.h namespace model), VaoLoader(VaoLoader.cpp i VaoLoader.h namespace core) i Render(Render.cpp i Render.h namespace core). Klasa Vao loader je ucitavala VAO(VertexArrayBuffer) koji se stoji od vise VBO(VertexBufferObject)-a u kojima se cuvaju nizovi indeksa i koordinate pozicija, normala i tekstura cvorova(tacaka) objekta. Kao rezultat ucitavanja u VAO dobijamo indentifikator VAO-a pridruzen objektu koji se zajedno sa brojem cvorova cuva u klasi RawModel. Pozivanjem klase Render prvo pripremamo teren za iscrtavanjem(raznim OpenGL i glut funkcijama kao sto je glClearColor i zatim koriscenjem podataka iz klase RawModel uz odgovarajuce OpenGL funkcije(glBindVertexArray, glDrawArray, ...) iscrtavamo sadrzaj na ekran.

### Koriscenje sejder programa
Kreirana klasa Shader(Shader.cpp i Shader.h namespace shader) koja sluzi za kompajliranje sejder programa koji su zadati kao i za komunikaciju programa sa sejder programima. Sejder programi su mini programi koji se oslanjaju na graficki procesor i u sustini transformisu ulazne podatke u izlazne. Imamo dve vrste sejder programa koje koristimo to su Vertex i Fragment sejderi. Sejder programe startujemo iz klase Render. Tokom ove faze smo u mogucnosti da pomocu sejder programa koji kao ulaz prihvata poziciju cvora generisemo izlaznu boju cvora kojoj za svaku od 3 parametra(RGB) odgovara koordinata cvora(XYZ) cime bismo na ekranu dobili prikaz vrlo sarenog objekta. Kasnije ce sejder programi imati dosta siru upotrebu.

### Koriscenje tekstura
Kreirane klase ModelTexture(ModelTexture.cpp i ModelTexture.h namespace texture) i TexturedModel(TexturedModel.cpp i TexturedModel.h namespace model). Pomocu klase VaoLoader citamo fajl koji sadrzi teksturu u png formatu koji se ucitava pomocu OpenGL funkcija(glGenTextures, glBindTexture ,glTexImage2D, ...) i kao rezultat dobijamo identifikator teksture koji se cuva u klasi ModelTexture. Klasa TexturedModel objedinjuje objekt sa njegovom teksturom tako sto cuva instancu klase RawModel zajedno sa instancom klase ModelTexture. Time jednom ucitani objekat ili teksturu mozemo koristiti na vise mesta i nacina(na primer mozemo koristiti istu instancu klase ModelTexture za sto i stolicu).
Sada sejder programi pocinju da imaju pravu ulogu tako sto ce startovanjem iz Render klase na osnovu ranije ucitanih koordinata tekstura objekta u VAO mapirati te koordinate sa koordinatama slike teksture i kao rezultat svakom cvoru ce biti pridruzena boja tacke sa slike koja je dobijena mapiranjem sejder programa.

#### Sada posle svega smo u stanju da iscrtamo na ekran kvadrat koji je teksturisan. Izgleda kao mnogo muke za tako mali ucinak ali to je baza koja ce uz manje izmene funkcionisati i za mnogo slozenije 3D objekte

### Izgled programa tokom ove faze
>![Faza 2 programa](https://github.com/MATF-RG18/RG146-vitez-reda-zmaja/blob/master/screenshots/Program_Stage2.png)

# Faza 3

### Upotreba entiteta i matrica transformacije
Kreirana klasa (Entity.cpp i Entity.h namespace entity) koja je zapravo instanca klase TexturedModel i sluzi da jednom kreiran i teksturisan model mozemo koristiti na vise mesta u programo tako sto cemo entitetu pridruziti razlicite transformacije. Tako na primer mozemo napraviti listu entita pod nazivom suma gde ce svaki entitet sadrzati istu instancu klase Textured model uz na primer nasumicne parametre za transliranje, rotiranje i skaliranje gde cemo kao rezultat dobiti teksturisane modele drveca razbacane po ekranu gde je svako drvo razlicite velicite ili je zakrivljeno. Takodje bi bilo neefikasno da svaki model obradjujemo i na svaku koordinatu primenjujemo transformacije koje su zadate. Umesto toga iskoristicemo sejder programe jer svakako svaka tacka koja se iscrtava vec mora da prodje njihovu obradu zbog teksturisanja pa cemo ujedno odraditi i transformacije cime cemo dosta dobiti na brzini. Da bi to bilo moguce potrebno je kreirati matricu transformacije, zbog toga ali i drugih matrica koje ce kasnije biti potrebne kreirana je biblioteka Math(Math.cpp i Math.h namespace utility) koja ce sluziti za razne matematicke obrade kao sto je i kreiranje matrice transformacije(Koristi se OpenGL Mathematics biblioteka glm) . Prilikom renderovanja u klasi Render za svaki entitet kreiracemo matricu transformacije na osnovu parametara koji se cuvaju u klasi Entity. Da bi sejder programi mogli da koriste matricu matricu moramo u Sejder klasi vezati za takozvanu uniformu promenljivu koja omogucava sejder programima da pristupe promenljivoj na osnovu njenog imena. Kako u sejder programima ima podrzan rad sa matricama svaki cvor koji prodje kroz sejder ce biti pomnozen matricom transformacije cime cemo na kraju dobiti transformisan model.

### Kreiranje kamere i koriscenje matrica pogleda i projekcije
Da bi prikazani entiteti izgledali realnije (npr da su udaljeniji predmeti manji od blizih) potrebna nam je matrica projekcije koju kreiramo unutar klase Render(trebalo bi u klasi Math ali zbog problema u implementaciji bi onda doslo do kruznog ukljucivanja zaglavlja). Matricu projekcije sluzi da definise nacin preslikavanja 3D obejkta u programu u 2D objekte koje vidimo na ekranu. Tokom renderovanja kreira se matrica projekcije na osnovu zadatih parametara(npr da li zelimo perspektivnu ili izometrijsku projekciju, koju zapreminu pogleda zelimo ...) i u Shader klasi se vezuje za uniformnu promenljivu da bi sejder program prilikom obrade nekog cvora mogao da pomnozi matricu sa koordinatama cvora.
Kako je potrebno da nas pogled na svet u programu ne bude fiksan vec da mozemo da se krecemo kroz njega potrebna nam je kamera i matrica pogleda. Tacnije kamere uvek ostaje na fiksnom mestu a ceo svet se transformise da bi izgledalo kao da se kamera krece kroz njega. Klasa Camera(Camera.cpp i Camera.h namespace entity) sadrzi informacije o trenutnoj poziciji nase zamisljenje kamere u svetu, kao i o uglu koji zaklapa sa sve tri ose. Te informacije se koriste da se pre faze renderovanja pomocu biblioteke Math izracuna matrica pogleda koja ce pomocu sejder programa sve prikazane modele transformisati suprotno od transformacije kamere da bi smo dobili osecaj kretanja kamere po svetu.

#### Nakon dorade projekta u mogucnosti smo da kao primer iscrtamo kocku koja je entitet i da joj povecavamo parametre rotacije tako da cemo imati rotirajucu kocku. Takodje mozemo povecavati parametre kamere da bi dobili efekat konstantnog zumiranja i odzumiranja.

### Izgled programa tokom ove faze
>![Faza 3 programa](https://github.com/MATF-RG18/RG146-vitez-reda-zmaja/blob/master/screenshots/Program_Stage3.png)

# Faza 4

### Ucitavanje slozenih 3D modela i kreiranje glavnog karaktera
Kreirana je klasa ObjLoader(ObjLoader.cpp i ObjLoader.h namespace core) koji ucitava .obj fajl koji cuva informacije o 3D objektu, obradjuje ga da bi dobili nizove indeksa, pozicija, koordinata i normala koje ucitavamo u VAO i dobijeni VAO identifikator pridruzujemo instanci klase RawModel. Jedan od modela se posebno izdvaja a to je glavni karakter, posto je on posebni entitet kreirana je klasa Player(Player.cpp i Player.h namespace entity) koja sadrzi sve informacije kao i klasa Entity i jos dodatne informacije kao sto su brzina kretanja igraca, brzina rotacije, obradjivanje ulaza sa tastature radi izracunavanja nove pozicije igraca itd. 
Vise o obj file formatu i kreiranju istog mozete pronaci [ovde](http://www.opengl-tutorial.org/beginners-tutorials/tutorial-7-model-loading/).

### Osvetljenje
Kreirana je klasa Light(Light.cpp i Light.h namespace entity) kaja cuva parametre osvetljenja kao sto su pozicija izvora svetla i boja svetla. Prilikom renderovanja pomocu sejder programa kombinujemo boju svetla koja se vezuje za uniformnu promenljivu i boju objekta da bi dobili novu boju objekta. U ovom delu obrade objekta nam je potreban niz normala koji se obradjuje u sejder programu radi realisticnijeg prikaza objekta pod svetlom kao sto je prikaz sjaja, refleksije i senki. Kako ne bih ulazio u detalje vise o tome moze da se nadje na [ovde](https://learnopengl.com/Lighting/Basic-Lighting).

#### Za sada mozemo da ucitamo obj fajl kreiran Blenderom ili nekim drugim program za obradu 3D modela kao i da vidimo kako ce model izgledati pod razlicitim osvetljenjem.

### Izgled programa tokom ove faze
>![Faza 4 programa](https://github.com/MATF-RG18/RG146-vitez-reda-zmaja/blob/master/screenshots/Program_Stage4.png)

# Faza 5

### Kreiranje ravnog terena
Da modeli i igrac ne bi lebdeli u vazduhu potrebna nam je neka podloga tj. teren. Klasa Terrain(Terrain.cpp i Teraain.h namespace terrain) koja cuva informacije o terenu kao sto su pozicija terena u svetu, velicinu terena, ModelTexture instancu za teren kao i RawModel instancu koju mi u klasi generisemo i ucitavao pomocu VaoLoader klase. Kreiranje terena nije nista drugo do pravljenje ekvidistantne mreze cvorova gde je rastojanje izmedju prvog i poalednjeg cvora po istoj osi jednako velicini terena(npr rastojanje izmedju gornje leve i donje leve tacke). Za sada u nizu pozicija svakog cvora koordinata y je postavljena na 0 dok cemo kasnije to promeniti da bi smo dobili realniji neravan teren. Trenutno teren mozemo iscrtavati pomocu Render klase i koriscenjem postojecih sejder programa ali kasnije ce se renderovanje i rad sejder programa razlikovati od programa za obican model pa su zato kreirane klase TerrainRenderer(TerrainRenderer.cpp i TerrainRenderer.h namespace core), TerrainShader(TerrainShader.cpp i TerrainShader.h namespace shader) kao i vertex i fragment sejder programi za teren. Konstruisana je i klasa MainRenderer(MainRenderer.cpp i MainRenderer.h namespace core) koja sadrzi zajednicke funkcije za sve razlicite rendere (za sada su to render modela i render terena) i sluzi za upravljanje ostalim renderima i sejder programima.

### Magla
Koriscenjem magle objekti su udaljeniji od kamere ce biti bledji i njihova boja ce se u zavisnosti od njihove udaljenosti utapati u boju neba(pozadine). Efekat magle postizemo tako sto cemo u sejder programima modela i terena pomocu uniformne varijable koja cuva boju neba i paremtra kao sto su gustina magle i brzine povecavanja gustine u odnosu na udaljenost(gradient) izmesati boju modela i boju neba koriscenjem funkcije mix.

### Multiteksturisanje
Teren koji smo generisali je iste teksture celom povrsinom. Ako na primer hocemo da neki delovi budu travnati neki vise zemljani kao i da imamo kamenu statzu koja nam je putokaz kroz teren , mozemo to postici koriscenjem multiteksturisanja. Napravicemo sliku tekstura za teren koja se sastoji od cetiri boje(crna plava crvena i zelena) gde je svakoj boji pridruzena tekstura(trave, zemlje, sveca, kamene staze) koja se na tom mestu preslikanom na teren treba iscrtati. Sejder program terana prvo cvor terena preslikava na sliku mape tekstura i odredjuje boju na toj mapi(na primer boja je 50% crna i 50% plava) zatim na osnovu toga mesa boje sa cvora tekstura koje su pridruze bojama (rezultat je boja koja je 50% travnata i 50% zemljana) cime mozemo imati i fine prelaze izmedju tekstura. Klasa TerrainTexture(TerrainTexture.cpp i TerrainTexture.h namespace texture) cuva identifikator teksture koja je ucitana, dok klasa TerrainTexturePack(TerrainTexturePack.cpp i TerrainTexturePack.h namespace texture)  cuva 4 instance TerrainTexture klase gde je svakoj instanci pridruzena neka od cetiri boje(crna, plava, zelena ili crvena). Sada klasa Terrain umesto ModelTexture instance cuva instancu TerrainTexturePack kao i instancu TerrainTexture koja je mapa tekstura i govori nam kako i gde da primenimo neku od tekstura iz TerrainTexturePack instance. Ove instance se koriste u TerrainRender klase kao i u Shader klasi i sejder programima.

### Kretanje igraca i kamere
U klasama Camera i Player se na osnovu obrade ulaza sa tastature koji se cuva u baferu da bi mogli da obradimo situaciju kada je vise tastera pritisnuto odjednom transformisu igrac i kamera. Pomocu funkcija move i handle u obe klase kotrolisemo nacin na koji ce se igrac i kamera kretati u zavisnosti od ulaza. Kamera je postavljena da zavisi od pozicije igraca tako da ce se u slucaju pomeranja igraca i kamera pomeriti. Takodje brzine pomeranja igraca i kamere su sinhronizovane uz pomoc klase FpsData(FpsData.cpp i FpsData.h namespace utility). To nam je bitno da bi se nezavisno od brzine racunara za isto vreme kamera i igrac isto pomerili sto dobijamo deljenjem parametra brzine sa trenutnim brojem brojem frejmova po sekundi.

#### Trenutno mozemo da kreiramo i ucitamo model igraca kao i teren koji je multiteksturisan i pomocu ulaza sa tastature i misa pokretati kameru i igraca

### Izgled programa tokom ove faze
>![Faza 5 programa](https://github.com/MATF-RG18/RG146-vitez-reda-zmaja/blob/master/screenshots/Program_Stage5.png)

# Faza 6

### Generisanje neravnog terena pomocu visinskih mapa
Kako smo prethodno za svaki cvor terena y koordinatu postavljali na 0 pa je teren bio ravan. Sada cemo uz pomoc grejskejl fotografije mapirati tacku na slici sa cvorom terena i na osnovu RGB vrednosti tacke na slici izracunati visinu terena. Kako pomocu biblioteke ImageMagick mozemo dobiti vrednosti R G B vrednosti koje su u intervalu [0,1] mnozenjem tih vrednosti dobijamo vrednost koju mnozimo parametrom maksimalne visine terena cime dobijamo vrednost u intervalu [0, MAX_HEIGHT] i tu vrednost pridruzujemo y koordinati cvora terena.

### Koalizija terena i igraca (ima bag ne funkcionise ispravno)
Potrebno je da se prilikom pomeranja igraca njegova y pozicija uskladi sa y vrednoscu terena da bi igrac uvek stajao na terenu. Ovo se postize dodeljivanjem povratne vrednosti funkcije getTerrainHeight klase Terrain y koordinati igraca. Kako je igrac retko tacno na poziciji cvora terena vec negde unutar kvadrata koje grade 4 cvora, visinu na kojoj je igrac racunamo pomocu aproksimacije interpolacijom u zavisnosti u kom delu kvadrata se igrac nalazi. Racunanje vrednosti interpolacije vrsimo  barryCentric funkcijom u biblioteci Math.

### Kutija neba
Prikaz neba u programu je postavljanje kocke koja za teksturu svake stranice ima teksturu neba koja spojena daje iluziju kontinuiranog prikaza neba. Kutija neba treba da se pomera zajedno sa igracem tako da igrac nikada ne moze da je napusti. U klasi SkyboxRenderer(SkyboxRenderer.cpp i SkyboxRenderer.h) kreiramo kocku neba zadavanjem koordinata, zatim pomocu VaoLoader ucitavamo teksture neba i objedinjujemo ih u jednu CUBEMAP teksturu koja se sastoji od 6 delova. Klasa SkyboxTextureData(SkyboxTextureData.cpp  i SkyboxTextureData.h namespace texture) skladisti visinu i sirinu teksture kao bafer tipa char koji redom skladisti nizove vrednosti crvene, zelene, plave i prozirnosti, vrednosti su i intervalu [0,255]. Podaci iz bafera se ucitvaju glTexImage2D funkcijom i dodeljuju stranici kocke. U SkyboxRenderer klasi se takodje koristi klasa SkyboxShader(SkyboxShader.cpp i SkyboxShader.h namespace shader) koja povezuje kutiju neba sa uniformnom promenljivom koja se posle koristi u sejder programima kutije neba.

### Smena dana i noci(ima bag ponekad ne funckionise dok se kamera ili igrac ne pomeri)
Kako bi program bio zanimljiviji ucitavamo dve kutije neba(dnevnu i nocnu) koje se vremenom smenjuju. Ovo se dogadja u klasi SkyboxRenderer gde se izracunava blend faktor koji odredjuje prozirnost jedne kutije neba u odnosu na drugu. Blend faktor je u intervalu [0,1] gde 0 znaci da je prva kutija neba vidljiva 100% a druga 0%,a za 1 vazi obratno. Stoga ciklicnim kretanjem vrednosti blend faktora od 0 do 1 u zavisnosti od vremena dobijamo iluziju smene dana i noci.

#### U trenutnoj fazi programa mozemo ucitati neravan teren koji realnije izgleda i dodati dnevno i nocno nebo sa smenom, takodje mozemo rotirati kutiju neba da bi dobili iluziju pomeranja oblaka. Takodje pozicija igraca ce se prilagodjavati visini terena.

### Izgled programa tokom ove faze (dnevno nebo)
>![Faza 6 programa (dan)](https://github.com/MATF-RG18/RG146-vitez-reda-zmaja/blob/master/screenshots/Program_Stage6_Day.png)

### Izgled programa tokom ove faze (nocno nebo)
>![Faza 6 programa (noc)](https://github.com/MATF-RG18/RG146-vitez-reda-zmaja/blob/master/screenshots/Program_Stage6_Night.png)

# Faza 7

### Iscrtavanje 2D grafike u 3D svetu (HUD - Heads Up Display)
Zbog potrebe za slikovitim prikazom odredjenih informacija na ekranu bilo je potrebno omoguciti iscrtavanje 2D grafike u postojecem 3D svetu programa. U klasi HudTexture(HudTexture.cpp i HudTexture.h namespace hud) cuvamo informacije o ucitanoj teksturi(tj. 2D slici koju zelimo da iscrtamo na ekran), poziciji, rotaciji i skaliranju 2D grafike. Kasnije u klasi HudRenderer(HudRenderer.cpp i HudRenderer.h namespace hud) ucitavamo u VAO koordinate kvadrata koji prekriva ceo ekran(kasnije se skaliranjem koja je sacuvana u klasi HudTexture menja njegova velicina). Pokretanjem metoda render slicno kao u prethodnim render funkcijama pozivamo sejder program pomocu klase HudShader(HudShader.cpp i HudShader.h namespace shader) koja povezuje ranije kreiranu matricu transformacije sa uniformnom promenljivom. Kako ne radimo sa 3D grafikom nisu nam potrebne matrice projekcije i pogleda(mada smo mogli koristiti ortografsku projekciju) i moramo onemogucite GL_DEPTH_TEST radi ispracnog iscrtavanja jer nemamo trecu dimenziju. Takodje da bi omogucili iscrtavanje 2D grafika sa providnim pozadinama u funkciji render omogucujemo GL_BLEND. Klasu HudRenderer ne pozivamo iz klase MainRenderer jer je potrebno odvojeno iscrtavati 2D i 3D grafiku, takodje nakon iscrtvanje funkcija renderer vraca GL_DEPTH_TEST i GL_BLEND na inicijalno stanje kako ne bi uticali na kasnije iscrtavanje grafike u drugim klasama.

### Iscrtavanje teksta
Kako je neophodno odredjene informacije prikazati tekstualno nastala je potreba za kreiranje klasa koje bi to omogucile. Klasa Font(Font.cpp i Font.h namespace font) je zasluzna za inicijalizovanje i rad sa bibliotekom FreeType koja nam omogucuje izvlacenje potrebnih informacija iz font fajlova(.ttf, .otf, ...). Kako bi program ucinili efikasnijim u klasi Font ucitavamo odmah sve informacije o ASCII karakterima(teksture, velicine kvadrata, pozicioniranje teksture u kvadratu, kao i poziciju kursora za sledeci karakter) koje cuvamo pomocu klase FontData(FontData.cpp i FontData.h namespace font) u mapi karaktera. Za definisanje nekog teksta koristimo klasu Text(Text.cpp i Text.h namespace font) koja sadrzi informacije o tekstu(nisku koju ispisujemo, boju teksta, font teksta kao i poziciju, rotaciju, i skaliranje teksta) koju kasnije koristimo u klasi FontRenderer(FontRenderer.cpp i FontRenderer.h namespace font) za iscrtavanje teksta na ekran. Klasa FontRenderer prvo kreira VAO koji omogucuje dinamicko iscrtavanje pa mozemo menjati informacije unutar njega umesto pravljenja velikog broja VAO-a za svaki karakter u tekstu. Kasnije pokrecemo sejder programe za font pomocu klase FontShader(FontShader.cpp i FontShader.h namespace shader) u kojima povezujemo ranije kreiranu matricu transformacije i boju teksta sa unuformnim promenljivama koje koriste sejder programi. Iteriramo kroz karaktere teksta, ucitavamo informacije o karakteru u dinamicki VAO i povezujemo odgovarajucu teksturu karaktera. Kako su informacije o karakterima u pikselima neophodno je transformisati ih procentualni format deljenjem vrednosti sa sirinom tj. visinom ekrana. Takodje kao u renderovanju HUD-a potrebno je omoguciti GL_BLEND, onemoguciti GL_DEPTH_TEST i kasnije ih vratiti na inicijalno stanje. Vise o iscrtavanju karaktera i njihovom pozicioniranju moze se naci [ovde](https://learnopengl.com/In-Practice/Text-Rendering). 

#### Tokom ove faze programa koristimo mogucnost renderovanje teksta za ispisivanje broja frejmova po sekundi, a takodje pomocu klasa za HUD iscrtavamo 2D grafiku na ekran(kasnije moze posluziti za iscrtavanje mini mape i ostalih elementa GUI-a).

### Izgled programa tokom ove faze
>![Faza 7 programa](https://github.com/MATF-RG18/RG146-vitez-reda-zmaja/blob/master/screenshots/Program_Stage7.png)


# Faza 8

### Koalizija terena i entiteta u igri (ispravljen bag)
Sada se igrac ali i ostali entiteti u igri ispravno pozicioniraju na povrsinu terena. Problem je bio sto se u funkciji za interpolaciju izmedju tacaka trougla salju neispravne koordinate tacke za koju trazimo visinu. Koordinate tacke trebaju biti u intervalu [0,1] jer je deo terena na kojem je tacka sveden na trougao sa jedinicnim koordinatama. Zbog nepaznje prilikom kucanja koda nisu eksplicitno kastovane int vrednosti u float pa je doslo do int deljenja i uvek su prosledjivane koordinate (0,0).

### Novi sistem za ucitavanje raznih vrsta modela.
Sa koriscenja tinyObj biblioteke i klase ObjLoader(ObjLoader.cpp i ObjLoader.h namespace core) preslo se na koriscenje Assimp biblioteke i klase Loader(Loader.cpp i Loader.h namespace core). Klasa loader nam omogucava da ucitamo 3 vrste modela: RawModel koji se sastoji od jednog ili vise delova(meseva eng. meshes) i nema teksturu; TexturedModel koji se sastoji od RawModela i vektora tekstura gde savaka tekstura odgovara jednom delu RawModel-a; AnimatedModel(AnimatedModel.cpp i AnimatedModel.h namespace model) koji se sastoji od TexturedModel-a, liste kostiju gde svaka kost predstavlja instancu klase Bone(Bone.cpp i Bone.h namespace model) i ona je hijerarhijski glavna kost dela modela, liste broja kostiju gde svaki broj odgovora ukupnom broju kostiju u delu modela, kao i listom animacije koje su instance klase Animation(Animation.cpp i Animation.h namespace animation) . Koriscenjem biblioteke assimp imamo mogucnost ucitavanja sirokog spekra fajlova kao sto su .obj, .dae, .fbx i drugi popularni fajlovi za cuvanje podataka o modelu.

### Iscrtavanje skeletalnog modela(delimicno funkcionise i ima bag)
Pomocu klase AnimatedModelRenderer(AnimatedModelRenderer.cpp i AnimatedModelRenderer.cpp namespace core) koja se pokrece iz klase MainRenderer slicno kao i prilikom iscrtavanja obicnih teksturisanih modela ucitavamo sejder programe(AnimatedModelVertexShader.txt i AnimatedModelFragmentShader.txt namespace shader) pomocu klase AnimatedModelShader(AnimatedModelShader.cpp i AnimatedModelShader.h namespace shader). Za razliku od renderovanja teksturisanog modela u sejder program se pomocu klase Loader u VAO koji se sastoji VBO-a osim pozicija, normala i koordinata tekstura ucitavaju indeksi kostiju kao i lista tezina. Takodje se ucitava i nova uniformna promenljiva koja  sadrzi niz matrica transformacije. Iterira se kroz svaki deo(mesh) od kog se model sastoji sto je takodje i ostalim render klasama izmenjeno jer sada se model moze sastojati od vise delova, ucitavaju se uniformne varijable za svaki deo modela i pozivaju se OpenGL funkcije za iscrtavanje. Kako je ovaj princip manje vise isti kao u ostalim klasama za renderovanje koje su prethodno opisane taj deo necemo detaljnije opisivati, vec ce se staviti akcenat na funkcionisanje sejder programa. Za svaku tacku unutar sejder programa dobijamo 3 koordinate pozicije tacke, 3 koordinate normale, 2 koordinate teksture, 4 indeksa kostiju sto je u programu maksimalan broj kostiju cije transformacije mogu da uticu na tacku koja se obradjuje, i 4 tezine gde svaka tezina redom odgovara jednom indeksu kostiju, u intervalu je od [0,1] i odredjuje u kojoj meri transformacija koske utice na tacku. Zbir svih tezina je priblizno jednak 1. U slucaju kada animacija nije aktivna sve matrice transformacija su jedinicne dok kada je animacija aktivna matrice se racunaju na osnovu informacija o animacije ali ce o tome biti vise reci u narednom delu. U prethodnim sejder programima smo krajnju poziciju(gl_Position) racunali tako sto smo prosledjenu poziciju tacke mnozili sa matricama projekcije, pogleda i transformacije. Sada kako promene kostiju uticu na poziciju tacke u prethodnoj jednacini umesto pozicije tacke koristimo novu poziciju koju dobijamo tako sto za svaku od 4 koske koje uticu na nju pristupamo nizu matrica transformacija kostiju pomocu indeksa kostiju i mnozimo je sa pozicijom tacke. Dobijeni proizvod opet pomnozimo sa odgovarajucom tezinom odgovarajuce koske, i zbir prethodna cetiri rezultata predstavlja novu poziciju tacke. U slucaju kada je model statican matrice transformacije su jedinicne pa je proizvod transformacije i pozicije jednak poziciji, kada tu poziciju pomnozimo sa tezinom i saberemo ih kako je zbir tezina jednak 1 tako ce i nova pozicija biti jednaka originalnoj poziciji tj. nema nikakvih promena u odnosu na prosledjenu poziciju u sejder programu. Zbog do sada nerazjasnjenih okolnosti u programu to nije slucaj pa nove pozicije nisu jednake originalnim i model se delimicno iscrtava i deformisan je. Taj problem se resio eksplicitnim mnozenjem tacke sa jedinicnom matricom umesto pristupanju matrici u nizu matrica transformacija kostiju. Resavanje prethodnog problema je dovelo do novog problema a to je nemogucnost koriscenja niza matrica cime smo onemogucili animiranje modela jer se uvek koristi eksplicitna jedinicna matrica.

### Animacije(nije provereno da li funkcionise zbog prethodnog baga)

### Izgled programa tokom ove faze
>![Faza 8 programa](https://github.com/MATF-RG18/RG146-vitez-reda-zmaja/blob/master/screenshots/Program_Stage8.png)


# Faza 9

### Cesticni sistem

### Izgled programa tokom ove faze
>![Faza 9 programa](https://github.com/MATF-RG18/RG146-vitez-reda-zmaja/blob/master/screenshots/Program_Stage9.png)

