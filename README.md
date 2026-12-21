Prosta baza danych w MySQL stworzona do nauki SQL-a i przećwiczenia typowych rzeczy operacyjnych (zamówienia, stany magazynowe, braki w danych).

Model opiera się na 5 tabelach:
- `customers` – klienci i warunki płatności
- `items` – kartoteka towarów (cena, stan minimalny)
- `orders` – nagłówki zamówień i statusy
- `order_items` – pozycje na zamówieniach (ile zamówiono vs ile wysłano)
- `stock_movements` – historia ruchów magazynowych (przyjęcia i wydania zamiast jednej kolumny ze stanem)
