========================================================

 OdbiornikRID_Mx – instrukcja instalacji i uruchomienia
 
<img src="py.jpg" alt="py" width="1200">
<img src="esp32c3.jpg" alt="esp32c3" width="600">
<img src="config.jpg" alt="Konfiguracja" width="600">
1. INSTALACJA STEROWNIKÓW USB-UART
   - Podłącz ESP32 do komputera kablem USB (z danymi).
   - Otwórz Menedżer urządzeń (Win+X → Menedżer urządzeń).
   - Po instalacji pojawi się port COMx (np. COM5).

2. FLASHOWANIE ESP32 (flash_download_tool_3.9.11.exe)
   - Uruchom tools/flash_download_tool_3.9.11.exe
   - Chip Type:  ESP32-C3 
   - WorkMode:   Develop
   - LoadMode:   UART
   - Kliknij OK.

   Ustawienia:
     COM:              COMx (ten z Menedżera urządzeń)
     BAUD:             921600
     Flash SPI Speed:  40MHz
     Flash SPI Mode:   DIO
     Flash Size:       4MB

   Pliki i adresy (kliknij "..." i wpisz adres):
     1) firmware/bootloader.bin          -> 0x0
     2) firmware/partition.bin           -> 0x8000
     3) firmware/odbiornik_c3.bin        -> 0x10000

   Zaznacz checkboxy przy każdym wierszu.
   Kliknij START.
   Poczekaj do "FINISH".
   Naciśnij RESET (EN) na płytce ESP32.

3. URUCHOMIENIE PROGRAMU PC
   - Uruchom OdbiornikRID_Mx.exe
   - Wybierz port COM (ten sam co przy flashowaniu).
   - Ustaw BAUD: 921600.
   - Kliknij "Połącz".
   - W terminalu powinny pojawić się linie JSON: {"type":"rid",...}

4. KONFIGURACJA
   - Auto-wykryj port COM – program sam znajdzie port ESP32.
   - Auto-wykryj prędkość – sprawdzi 921600/460800/230400/115200.
   - Pokaż trasę wszystkich / jednego – rysuje trasy na mapie.
   - Czas trasy [s] – ile sekund wstecz rysować (domyślnie 120).
   - Zapis loga (KML) – zapisuje trasę do pliku KML (Google Maps)
     w katalogu programu, nazwa: data_godzina_odbiornikMx.kml.

5. ROZWIĄZYWANIE PROBLEMÓW
   - Brak portu COM: sprawdź sterowniki (CP210x/CH340), kabel USB (dane).
   - Flashowanie nie startuje: przytrzymaj BOOT, naciśnij RESET, puść BOOT.
   - Brak danych w terminalu: sprawdź prędkość (921600), czy ESP32 nie jest
     w trybie bootloadera (naciśnij RESET).
   - Program nie widzi ESP32: zamknij Arduino IDE, monitor szeregowy itp.

6. PLIKI W PACZCE
   - OdbiornikRID_Mx.exe                  – program PC
   - bin/bootloader.bin                   – bootloader (0x0)
   - bin/partition.bin                    – tabela partycji (0x8000)
   - bin/odbiornik_c3.bin                 – główny firmware (0x10000)
   - tools/flash_download_tool_3.9.11.exe – narzędzie do flashowania
  
   - INSTRUKCJA.txt                       – ten plik

============================================================

DODANO

<img src="1.jpg" alt="stl" width="600">
<img src="2.jpg" alt="stl" width="600">
<img src="3.jpg" alt="stl" width="600">
<img src="4.jpg" alt="stl" width="600">
