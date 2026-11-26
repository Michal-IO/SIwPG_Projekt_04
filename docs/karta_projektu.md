# Karta projektu

Wersja: [1 po P1 / 2 po P2] · Data: [2026-11-26]

| Pole | Wasza odpowiedź |
| --- | --- |
| Zespół (imiona, loginy GitHub) | Mateusz Sobiecki MateuszSO48, Michał Wilk Michal-IO|
| Temat (numer z listy albo własny) | 4. Zajętość parkingów P+R z ortofotomapy|
| Pytanie i odbiorca | Czy istnieje potrzeba powiększenia powierzchni parkingowej w Krakowie, odbiorcą jest zarząd transportu publicznego w Krakowie|
| Obszar i jednostka analizy | Kraków, wszystkie dostępne parkingi na tym obszarze|
| Zmienna celu i źródło etykiet | liczba dostępnych miejsc parkingowy,  ortofotomapa GUGIK|
| Dane: źródła, okres, format, licencja, dostęp | Ortofotomapa GUGIK w obszarze Krakowa, OSM, BDOT10K|
| Cechy (wstępna lista) | dostępność miejsca, liczba miejsc|
| Model bazowy i model AI | zliczenie aut na parkingu z wykorzystaniem ortofotomapy, detektor YOLO|
| Miara sukcesu | ile średnio miejsc parkingowych jest dostępnych na danym parkingu|
| Walidacja: jak dzielicie dane i dlaczego | podział danych względem dzielnic Krakowa|
| Produkt GIS: warstwa i mapa | warstwa GeoPackage z danymi parkingami|
| Ryzyka i plan B | nieprawidłowe dane dla poszczególnych zobrazowań|

## Szybki test danych (P1)

Wklejcie metryczkę z notatnika `00_start.ipynb`. Mapę `00_start_mapa.png` z folderu `GeoAI_projekt` na Dysku wgrajcie do folderu `wyniki` i wstawcie tu kod `![Mapa z testu danych](../wyniki/00_start_mapa.png)`.

<img width="879" height="292" alt="image" src="https://github.com/user-attachments/assets/9cc3da09-fd5e-4956-88b7-e9de1514d874" />


## Wskazówki

Przykład z W1, bezpieczeństwo pieszych:

- **Pytanie i odbiorca:** które przejścia dla pieszych zmodernizować najpierw; zarządca dróg w mieście.
- **Jednostka:** jedno przejście dla pieszych w Krakowie.
- **Zmienna celu:** liczba wypadków z udziałem pieszych w ciągu 5 lat, SEWIK.
- **Model bazowy i model AI:** liczba wypadków z poprzednich lat; boosting gradientowy.
- **Miara sukcesu:** ile przejść z rzeczywistej pierwszej dwudziestki model stawia w swojej pierwszej dwudziestce.
- **Walidacja:** po dzielnicach i na późniejszym okresie.
- **Ryzyko i plan B:** część zdarzeń bez współrzędnych; plan B: analiza na odcinkach ulic.

Pytanie zaczyna się od decyzji, nie od metody: „które przejścia zmodernizować najpierw”, a nie „zbudujmy sieć neuronową”.
