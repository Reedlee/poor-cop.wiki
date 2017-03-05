**Как получить точки**
Отправить GET запрос:
* Окружение разработчика

`curl -i -H "Accept: application/json" http://localhost:3000/ `

**Как сохранить точку**
Отправить POST запрос
* Окружение разработчика

`curl -H "Content-type: application/json" -i -H "Accept: application/json" -X POST -d '{"point":
{"latitude":"11.111111","longitude":"22.222222"}}' http://localhost:3000/points`

**Как удалить точку**
Отправить DELETE запрос

* Окружение разработчика
`curl -H "Content-type: application/json" -i -H "Accept: application/json" -X DELETE http://localhost:3000/points/16 `

**Как подтвердить точку**
Отправить GET запрос
* Окружение разработчика

`curl -i -H "Accept: application/json" http://localhost:3000/points/:id/confirm `