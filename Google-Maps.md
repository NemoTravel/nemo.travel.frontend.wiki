В виджете поиска отелей реализована возможность просмотра расположения отелей на интерактивной карте. В качестве сервиса карт используется сервис [Google Maps](https://developers.google.com/maps/?hl=ru).

## API ключ
Для функционирования карт на основе Google Maps, необходим API ключ, получить который можно следуя официальному руководству https://developers.google.com/maps/documentation/javascript/get-api-key?hl=ru

## Передача API ключа в виджет
Передать API ключ Google Maps в виджет можно несколькими способами:
* Подключить скрипт для работы Google Maps самостоятельно 
`<script async defer src="https://maps.googleapis.com/maps/api/js?key=YOUR_API_KEY&callback=initMap" type="text/javascript"></script>`.
* Указать ключ в настройках в системе `Nemo`: настройка `Ключ для Google Maps API` в разделе `Настройки системы -> Интеграция -> Nemo 1.0 (JSON API)`.
* Подставлять ключ в ответ JSON API в объект `user.settings.googleMapsApiKey` (при использовании проксирующих сервисов для `Nemo JSON API`).