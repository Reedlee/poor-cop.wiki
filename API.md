### 1. Как получить точки
#### Отправить GET запрос на
* https://turajol.herokuapp.com/
* header: "Accept: application/json"



### 2. Как сохранить точку
#### Отправить POST запрос на
* https://turajol.herokuapp.com/points
* header: "Accept: application/json, Content-type: application/json"
* body(тело запроса): {point: {"latitude":"11.111111","longitude":"22.222222"}}



### 3. Как удалить точку
#### Отправить DELETE запрос на 
* https://turajol.herokuapp.com/points/16
`(где 16 это id точки)`
* header: "Accept: application/json, Content-type: application/json"



### 4. Как подтвердить точку
#### Отправить GET запрос
* https://turajol.herokuapp.com/points/16/confirm/  
`(где 16 это id точки)`
* header: "Accept: application/json, Content-type: application/json"
