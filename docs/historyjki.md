### R-01 Przeglądanie katalogu gier (Must)
Jako klient chcę przeglądać katalog gier, aby znaleźć interesujący mnie tytuł.
- Zakładając, że w katalogu znajdują się gry na różne platformy
- Gdy klient wybiera platformę PlayStation
- Wtedy system wyświetla gry dostępne na tej platformie

### R-02 Rejestracja klienta (Must)
Jako klient chcę utworzyć konto, aby korzystać z wypożyczalni internetowej.
- Zakładając, że klient podaje poprawne dane
- Gdy zatwierdza formularz rejestracji
- Wtedy system tworzy nowe konto klienta

### R-03 Rezerwacja gry (Must)
Jako klient chcę zarezerwować dostępną grę, aby mieć pewność, że będę mógł ją wypożyczyć.
- Zakładając, że gra jest dostępna w wybranym terminie
- Gdy klient zatwierdza rezerwację
- Wtedy system zapisuje rezerwację i blokuje egzemplarz na ten termin

### R-04 Zwrot gry (Must)
Jako pracownik chcę zarejestrować zwrot gry, aby zaktualizować jej dostępność.
- Zakładając, że klient posiada aktywne wypożyczenie
- Gdy pracownik rejestruje zwrot gry
- Wtedy system kończy wypożyczenie i aktualizuje status egzemplarza

### R-05 Przedłużenie wypożyczenia (Should)
Jako klient chcę przedłużyć wypożyczenie online, aby dłużej korzystać z gry.
- Zakładając, że gra nie jest zarezerwowana przez innego klienta
- Gdy klient wybiera opcję przedłużenia
- Wtedy system aktualizuje termin zwrotu

### R-06 Naliczanie kar (Should)
Jako pracownik chcę, aby system automatycznie naliczał kary, aby uniknąć ręcznego obliczania opłat.
- Zakładając, że klient przekroczył termin zwrotu
- Gdy system wykrywa opóźnienie
- Wtedy system nalicza karę zgodnie z cennikiem

### R-07 Zarządzanie katalogiem (Should)
Jako administrator chcę dodawać nowe gry do katalogu, aby aktualizować ofertę wypożyczalni.
- Zakładając, że administrator jest zalogowany
- Gdy dodaje nowy tytuł i uzupełnia wymagane dane
- Wtedy system zapisuje grę w katalogu

### R-08 Płatność online (Should)
Jako klient chcę opłacić rezerwację przez internet, aby nie musieć płacić osobiście.
- Zakładając, że klient posiada aktywną rezerwację
- Gdy płatność online zostaje zaakceptowana
- Wtedy system oznacza rezerwację jako opłaconą

### R-09 Historia wypożyczeń (Could)
Jako klient chcę przeglądać historię wypożyczeń, aby sprawdzić wcześniej wypożyczane gry.
- Zakładając, że klient posiada zakończone wypożyczenia
- Gdy otwiera historię swojego konta
- Wtedy system wyświetla listę wcześniejszych wypożyczeń

### R-10 Przypomnienia o zwrocie (Could)
Jako klient chcę otrzymywać przypomnienia o terminie zwrotu, aby uniknąć dodatkowych opłat.
- Zakładając, że klient posiada aktywne wypożyczenie
- Gdy zbliża się termin zwrotu
- Wtedy system wysyła przypomnienie e-mail

Wybrane:
R-01 – Przeglądanie katalogu gier
R-02 – Rejestracja klienta
R-03 – Rezerwacja gry
