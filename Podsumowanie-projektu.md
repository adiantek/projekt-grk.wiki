mgła:
- zrobiona w post processingu
- zmienia kolor oraz gęstość w zależności od wysokości Y (im niżej dna - tym ciemniej i gęściej)
- użyta funkcja eksponencjalna, a nie liniowa

pływające ryby:
- pływają razem
- algorytm boids
- ruch oparty na fizyce
- da się je łapać (dostają efekt glow po najechaniu na nich myszką)
- mają swimming motion na poziomie shadera

skybox:
- przesuwa się razem z kamerą
- jest zrobiony jako tekstura typu CUBEMAP
- rysowany za pomocą 14 wierzchołków GL_TRIANGLE_STRIP (kostka Q_3 ma ścieżkę Hamiltona)
- jest ładny

sterowana łódź podwodna:
- ma kości na GPU (przekazywane są macierze do shadera i na GPU są wszystkie obliczenia)
- wszystkie animacje zrobione ręcznie na CPU (nie są użyte żadne gotowe "key-animations")
- robocik pobiera ze świata wysokość, która liczona jest na współrzędnych barycentrycznych
- dobrze utrzymuje szybkość chodzenia niezależnie od tego, czy jest 1000 FPS czy 10 FPS
- Inverse Kinematics na nogach, dzięki czemu robot dostosowuje się w pełni do terenu

ukształtowanie terenu:
- rośliny rysowane za pomocą glDrawArraysInstanced (macierze przekazywane przez wielką jedną teksturę)
- frustum powoduje, że nie są rysowane chunki, które są poza obszarem kamery (sprawdzane po AABB chunku)
- również mają swimming motion

generowanie terenu:
- szum zaimplementowany na GPU (dane pobierane asynchronicznie za pomocą glFenceSync)
- są 3 różne tekstury terenu - nad poziomem trawa, potem piasek, potem jakiś inny rodzaj ziemi
- teren nieskończony, odładowanie i ładowanie chunków jest gdy się poruszamy od najbliższych do najdalszych
- każdy chunk ma swój osobny seed, co powoduje, że po odładowaniu i zaladowaniu ponownie rośliny będą w tym samym miejscu

water caustics:
- symulacja fal morskich przy użyciu fal Gerstnera
- wykorzystanie mapy środowiska
- kaustyki obliczane techniką śledzenia promieni świetlnych
- wykorzystanie blura

shadow maps:
- osobno jest render (i osobne jest frustum) renderujące tylko to, co ma rzucić cień
- chunki przyjmują cień i renderują
- cienie liczone są co 0,032 sek (w celu optymalizacji - nie ma sensu kalkulować cienie co klatkę)

modele:
- częściowo pobrane z internetu, częściowo wykonane samodzielnie
- do robota dołożone kości, plus wyposażenie go w śmigła
- kamienie i trawa robione samodzielnie przy użyciu smart materials
- dorabiane tektury - albedo/normal/height/ao
- redukowanie liczby wierzchołków pobranych modeli

parallax mapping:
- jest na chunkach, każda tekstura ma height mapę, normal mapping, ambient, itd.
- widać to szczególnie na kostce, że to działa

boids:
- zaimplementowane przy pomocy physx na rybach

realistic swimming motion:
- jest na roślinach i rybach na poziomie shadera

------

silnik fizyczny physx:
- zintegrowanie w projekcie silnika fizycznego physx od Nvidii
- ryby robot oraz podłoże są obiektami fizycznymi w silniku
- obiekty dynamiczne wykorzystują AABB
- podłoże jest zaimplementowane jako mapa wysokości (Height Field)
- wykorzystanie raycastów do łapania dynamicznych obiektów
- wykorzystanie sweep do łapania wielu dynamicznych obiektów na raz
- możliwość umieszczania w świecie różnych kształtów jako obiekty dynamiczne i statyczne
- możliwość usuwania wcześniej położonych obiektów
- zawieszanie symulacji obiektów znajdujących się daleko od użytkownika i wznawianie gdy ponownie znajdą się blisko
- uproszczona symulacja fizyki wody: uproszczona siła wyporu oraz opór powietrza i wody
- podświetlania obiektów na które celuje użytkownik

kamera:
- 3 osobowa, podpięta pod sterowaną łódź podwodną, z opcją rotacji wokół łodzi
- kamera koliduje z obiektami i przybliża się do robota aby uniknąć wejścia w obiekt

kontroler:
- dziala dobrze też niezależnie od liczby FPS

resource loader:
- zrobiony został loader, który wczytuje max X obrazków/shaderów na ramkę tak, aby uniknąć efektu "Brak odpowiedzi"
- wczytuje poprawnie pliki PNG z 16-bitowymi kolorami (rgb48 np. albo r16)
- wszystkie uniformy są pobierane raz, dzięki czemu nie ma żadnych synchronicznych odwołań do GPU

OpenGL:
- testowane wszystko z włączonym glDebugMessage (brak jakichkolwiek warningów)
- wykonwywane profilowanie za pomocą NVIDIA Nsight Graphics w celu osiągnięcia jak najlepszej wydajności (ale nie pogarszając na jakości)
- cross-platform (działa na Linux, w przeglądarce, Windows)

OpenAL:
- użyliśmy OpenAL do dźwięku przestrzennego - otwierając skrzynkę słychać, z której strony jest skrzynka