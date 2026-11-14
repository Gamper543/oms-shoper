# OMS Shoper – dokumentacja aplikacji

## Cel

Program na komputer z Windows, używany wyłącznie przez TurboFutro.pl do pakowania i wysyłki zamówień z własnego konta Allegro. Nie jest udostępniany innym sprzedawcom.

## Co robi

1. Pobiera zamówienia gotowe do realizacji.
2. Tworzy przesyłkę przez Wysyłam z Allegro i pobiera etykietę.
3. Ustawia status realizacji „Do wysłania”.
4. Drukuje etykietę.

## Autoryzacja

OAuth 2.0, `device_code`. Tokeny są zapisane lokalnie na komputerze sprzedawcy w postaci zaszyfrowanej i odświeżane automatycznie.

## Uprawnienia i zasoby

| Uprawnienie | Zasoby |
| --- | --- |
| `allegro:api:orders:read` | `GET /order/checkout-forms`<br>`GET /order/checkout-forms/{id}`<br>`GET /order/checkout-forms/{id}/shipments` |
| `allegro:api:orders:write` | `PUT /order/checkout-forms/{id}/fulfillment` |
| `allegro:api:shipments:read` | `GET /shipment-management/delivery-proposals/{orderId}`<br>`GET /shipment-management/shipments/create-commands/{commandId}`<br>`GET /shipment-management/shipments/{shipmentId}`<br>`POST /shipment-management/label` |
| `allegro:api:shipments:write` | `POST /shipment-management/shipments/create-commands` |
| `allegro:api:sale:offers:read` | `GET /sale/product-offers/{offerId}` (zdjęcie produktu na ekranie pakowania) |

## Dane kupujących

Używane tylko do realizacji zamówienia, przechowywane lokalnie na komputerze sprzedawcy, nieprzekazywane innym podmiotom.

## Kontakt

kontakt@turbofutro.pl
