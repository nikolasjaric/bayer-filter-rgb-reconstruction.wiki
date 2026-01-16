## Frequency-Domain Demosaicing
Frequency-domain demosaicing je metoda za rekonstrukciju punih RGB slika iz Bayer Color Filter Array (CFA) podataka koja koristi Fourierovu analizu za separaciju luminance (svjetlina) i krominance (boja) komponenti. Ova metoda se temelji na istraživanjima Alleysson et al. (2005) i Dubois (2005), koji su pokazali da CFA signal može biti interpretiran kao multipleksirana kombinacija akromatskih (luminance) i kromatskih (krominance) signala u frekvencijskoj domeni.
# Instalacija i pokretanje
Za pokretanje koda potrebni su sljedeći Python paketi: numpy, opencv-python (cv2), glob i os. Paketi se mogu instalirati pomoću pip naredbe: pip install numpy opencv-python, a programski kod se može pokrenuti direktno iz terminala naredbom: python frequency_reconstruction.py. 
# Implementacija algoritama
_rggb_masks(shape)
Kreira tri binarne maske koje identificiraju pozicije crvenih, zelenih i plavih piksela u Bayerovu uzorku.
_bayer_from_packed_rgb(packed_rgb)
Pretvara neinterpoliranu RGB reprezentaciju slike u jednokanalni Bayer CFA signal korištenjem Bayer maski. 
_estimate_luminance_fourier(cfa, cutoff=0.45)
Funkcija koristi FFT za prijenos CFA signala u frekvencijsku domenu, primjenjuje Gaussov niskopropusni filtar za izolaciju luminance komponente te zatim vraća signal u prostornu domenu i raspodjeljuje ga po RGB kanalima.
_interpolate_chrominance(ch, ksize=7, sigma=1.5)
Interpolira krominance komponentu Gaussovim filtrom, iskorištavajući činjenicu da je vizualni sustav manje osjetljiv na prostornu rezoluciju boje nego svjetline.
_demosaic_fourier(cfa) (glavni demosaicing algoritam)
Funkcija rekonstruira RGB sliku iz CFA signala tako da izdvaja luminancu, računa rezidual krominance, interpolira boje te ih kombinira u završne RGB kanale.
frequency_reconstruction(input_path, output_path)
Automatizira demosaicing za sve slike u zadanom direktoriju te sprema rekonstruirane RGB slike u izlazni direktorij.

# Prednosti i nedostaci
Frequency-domain metoda ima nekoliko značajnih prednosti. Metoda je teorijski utemeljena na matematičkoj analizi CFA signala u Fourierovoj domeni, što omogućuje sustavnu separaciju luminance i krominantnih komponenti. Precizno dizajnirani filtri minimiziraju preslušavanje između komponenti, odnosno artefakte lažnih boja i cross-luminance efekte. Algoritam radi jednim prohodom kroz sliku što rezultira dobrom računalnom efikasnošću, a kvaliteta rekonstrukcije je konkurentna najboljim postojećim metodama. Metoda također ima prednost što izravno procjenjuje luminancu iz CFA signala bez potrebe za zasebnom interpolacijom zelenog kanala. S druge strane, metoda ima i određena ograničenja i artefakte. Kada se spektri luminance i krominance preklapaju u frekvencijskoj domeni, nastaju karakteristični vizualni artefakti kao što su zamućenje (blurring), mrežasti uzorci (grid), akvarelni efekt (watercolor) i lažne boje (false color). U slikama s ekstremno visokim frekvencijskim detaljima (fine teksture, rešetke, žice), spektralno preklapanje između luminance i krominance može uzrokovati rezidualne artefakte jer potpuna separacija u takvim slučajevima nije moguća bez gubitka informacija. Parametri filtara (cutoff = 0.45, Gaussov kernel 7×7, σ = 1.5) su fiksni i nisu prilagođeni lokalnim karakteristikama slike pa adaptivni pristupi mogu dati bolje rezultate u heterogenim slikama. FFT može uvesti oscilacijske artefakte oko oštrih rubova zbog Gibbsovog fenomena. Metoda zahtijeva više memorije jer obrađuje cijelu sliku odjednom te ne iskorištava lokalnu koherentnost kao adaptivne metode temeljene na detekciji rubova.

