# Faza 1

## Kreiranje osnovnih delova programa

Kreirana klasa Engine(Engine.cpp i Engine.h namespace core) koja je zaduzena za glut i OpenGL inicijalizacije, takodje je kreiran i Test.cpp fajl koji sluzi za pokretanje programa.
U ovoj fazi program kreira prazan prozor bele pozadine.

## Izgled programa tokom ove faze

>![Faza 1 programa](https://github.com/MATF-RG18/RG146-vitez-reda-zmaja/blob/master/screenshots/Basic_program.png)

# Faza 2

### Koriscenje podataka o jednostavnijim objektima za njihov prikaz na ekranu

Kreirane klase RawModel(RawModel.cpp i RawModel.h namespace model), VaoLoader(VaoLoader.cpp i VaoLoader.h namespace core) i Render(Render.cpp i Render.h namespace core). Klasa Vao loader je ucitavala VAO(VertexArrayBuffer) koji se stoji od vise VBO(VertexBufferObject)-a u kojima se cuvaju nizovi indeksa i koordinate pozicija, normala i tekstura cvorova(tacaka) objekta. Kao rezultat ucitavanja u VAO dobijamo indentifikator VAO-a pridruzen objektu koji se zajedno sa brojem cvorova cuva u klasi RawModel. Pozivanjem klase Render prvo pripremamo teren za iscrtavanjem(raznim OpenGL i glut funkcijama kao sto je glClearColor i zatim koriscenjem podataka iz klase RawModel uz odgovarajuce OpenGL funkcije(glBindVertexArray, glDrawArray, ...) iscrtavamo sadrzaj na ekran.

### Koriscenje sejder programa
Kreirana klasa Shader(Shader.cpp i Shader.h namespace shader) koja sluzi za kompajliranje sejder programa koji su zadati kao i za komunikaciju programa sa sejder programima. Sejder programi su mini programi koji se oslanjaju na graficki procesor i u sustini transformisu ulazne podatke u izlazne. Imamo dve vrste sejder programa koje koristimo to su Vertex i Fragment sejderi. Sejder programe startujemo iz klase Render. Tokom ove faze smo u mogucnosti da pomocu sejder programa koji kao ulaz prihvata poziciju cvora generisemo izlaznu boju cvora kojoj za svaku od 3 parametra(RGB) odgovara koordinata cvora(XYZ) cime bismo na ekranu dobili prikaz vrlo sarenog objekta. Kasnije ce sejder programi imati dosta siru upotrebu.

### Koriscenje tekstura
Kreirane klase ModelTexture(ModelTexture.cpp i ModelTexture.h namespace texture) i TexturedModel(TexturedModel.cpp i TexturedModel.h namespace model). Pomocu klase VaoLoader citamo fajl koji sadrzi teksturu u png formatu koji se ucitava pomocu OpenGL funkcija(glGenTextures, glBindTexture ,glTexImage2D, ...) i kao rezultat dobijamo identifikator teksture koji se cuva u klasi ModelTexture. Klasa TexturedModel objedinjuje objekt sa njegovom teksturom tako sto cuva instancu klase RawModel zajedno sa instancom klase ModelTexture. Time jednom ucitani objekat ili teksturu mozemo koristiti na vise mesta i nacina(na primer mozemo koristiti istu instancu klase ModelTexture za sto i stolicu).
Sada sejder programi pocinju da imaju pravu ulogu tako sto ce startoanjem iz Render klase na osnovu ranije ucitanih koordinata tekstura objekta u VAO mapirati te koordinate sa koordinatama slike teksture i kao rezultat svakom cvoru ce biti pridruzena boja tacke sa slike koja je dobijena mapiranjem sejder programa.

#### Sada posle svega smo u stanju da iscrtamo na ekran kvadrat koji je teksturisan. Izgleda kao mnogo muke za tako mali ucinak ali to je baza koja ce uz manje izmene funkcionisati i za mnogo slozenije 3D objekte

## Izgled programa tokom ove faze
>![Faza 2 programa](https://github.com/MATF-RG18/RG146-vitez-reda-zmaja/blob/master/screenshots/Program_Stage2.png)

