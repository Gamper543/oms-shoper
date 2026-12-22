# OMS Shoper – dokumentacja aplikacji

## Cel

Panel do obsługi zamówień, używany wyłącznie przez TurboFutro.pl na własnych kontach sprzedawcy Allegro: pakowanie i wysyłka zamówień, stany magazynowe ofert oraz zwroty i reklamacje. Nie jest udostępniany innym sprzedawcom.

Aplikacja działa na własnym serwerze sprzedawcy i jest dostępna przez przeglądarkę po zalogowaniu hasłem i kodem jednorazowym (2FA).

## Co robi

1. Pobiera zamówienia gotowe do realizacji z połączonych kont Allegro. Zamówienia z przesyłką elektroniczną są domyślnie pomijane.
2. Tworzy przesyłkę przez Wysyłam z Allegro, pobiera i drukuje etykietę.
3. Ustawia status realizacji (domyślnie „Do wysłania”).
4. Pokazuje zdjęcia produktów na ekranie pakowania.
5. Synchronizuje stany, ceny i sygnatury (SKU) ofert powiązanych z magazynem sprzedawcy oraz wznawia lub wstrzymuje oferty.
6. Obsługuje zwroty i reklamacje: pobiera zwroty kupujących, sprawdza status paczki zwrotnej, zleca zwrot płatności, odmawia zwrotu z podaniem powodu i składa wniosek o zwrot prowizji.
7. Wysyła kupującemu wiadomości dotyczące zwrotu lub reklamacji przez Centrum wiadomości, w razie potrzeby z fakturą korygującą w załączniku.

Decyzję o zwrocie płatności lub odmowie podejmuje zawsze sprzedawca w panelu.

## Autoryzacja

OAuth 2.0, `device_code`. Każde konto Allegro jest autoryzowane osobno. Tokeny są zapisane na serwerze sprzedawcy w postaci zaszyfrowanej (AES-256-GCM) i odświeżane automatycznie.

## Uprawnienia i zasoby

| Uprawnienie | Zasoby |
| --- | --- |
| `allegro:api:orders:read` | `GET /order/checkout-forms`<br>`GET /order/checkout-forms/{id}`<br>`GET /order/checkout-forms/{id}/shipments`<br>`GET /order/customer-returns`<br>`GET /order/customer-returns/{customerReturnId}`<br>`GET /order/refund-claims`<br>`GET /order/carriers`<br>`GET /order/carriers/{carrierId}/tracking` |
| `allegro:api:orders:write` | `PUT /order/checkout-forms/{id}/fulfillment`<br>`POST /order/customer-returns/{customerReturnId}/rejection`<br>`POST /order/refund-claims` |
| `allegro:api:shipments:read` | `GET /shipment-management/delivery-proposals/{orderId}`<br>`GET /shipment-management/shipments/create-commands/{commandId}`<br>`GET /shipment-management/shipments/{shipmentId}`<br>`POST /shipment-management/label` |
| `allegro:api:shipments:write` | `POST /shipment-management/shipments/create-commands` |
| `allegro:api:sale:offers:read` | `GET /sale/offers`<br>`GET /sale/product-offers/{offerId}`<br>`GET /sale/products/{productId}` |
| `allegro:api:sale:offers:write` | `PATCH /sale/product-offers/{offerId}` (stan, sygnatura)<br>`PUT /sale/offer-quantity-change-commands/{commandId}`<br>`PUT /sale/offer-price-change-commands/{commandId}`<br>`PUT /sale/offer-publication-commands/{commandId}` |
| `allegro:api:payments:read` | odczyt informacji o zwrotach płatności (zadeklarowane, obecnie bez wywołań) |
| `allegro:api:payments:write` | `POST /payments/refunds` |
| `allegro:api:messaging` | `POST /messaging/messages`<br>`POST /messaging/message-attachments`<br>`PUT /messaging/message-attachments/{attachmentId}` |
| `allegro:api:profile:read` | `GET /me` (login połączonego konta) |

## Dane kupujących

Używane tylko do realizacji zamówień oraz obsługi zwrotów i reklamacji. Przechowywane na serwerze sprzedawcy, nieprzekazywane innym podmiotom w celach niezwiązanych z realizacją zamówienia.

## Kontakt

kontakt@turbofutro.pl
