## 1. Как получить точки
### Отправить GET запрос на
* https://turajol.herokuapp.com/
* header: "Accept: application/json"

## 2. Как сохранить точку
### Отправить POST запрос на
* https://turajol.herokuapp.com/points
* header: "Accept: application/json, Content-type: application/json"
* body(тело запроса): {"latitude":"11.111111","longitude":"22.222222"}}

## 3. Как удалить точку
Отправить DELETE запрос

* Окружение разработчика
`curl -H "Content-type: application/json" -i -H "Accept: application/json" -X DELETE http://localhost:3000/points/16 `

## 4. Как подтвердить точку
Отправить GET запрос
* Окружение разработчика

`curl -i -H "Accept: application/json" http://localhost:3000/points/:id/confirm `