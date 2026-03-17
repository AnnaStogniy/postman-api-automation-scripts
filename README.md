# Автоматизація тестування API: Написання скриптів та перевірок у Postman

Цей проект є продовженням тестування API [Swagger Petstore](https://petstore.swagger.io/). Демонстрація навичок написання автоматизованих тестів мовою JavaScript всередині Postman.

---

##  Реалізовані тестові сценарії

### 1. Валідація успішного статус-коду (Status Code 200)
* Запит: GET /store/order/{orderId}
* Опис тесту: Перевірка того, що при запиті існуючого замовлення сервер повертає успішний статус 200 OK. Використано метод pm.response.to.have.status().
<img width="1146" height="668" alt="image" src="https://github.com/user-attachments/assets/5a28ea6c-8b5f-435c-92dc-838dc7bae033" />


### 2. Валідація даних у тілі відповіді (Response Body)
* Запит: GET /user/{username}
* Опис тесту: Отримання даних із JSON-відповіді сервера та перевірка того, що поле username містить правильне значення (у даному випадку — "Anna11").
<img width="1280" height="745" alt="image" src="https://github.com/user-attachments/assets/3a256bba-937c-4bcd-92d3-9270087f9c04" />


### 3. Валідація статус-коду помилки (Status Code 404) - Negative Test
* Запит: GET /user/{username} (після видалення користувача)
* Опис тесту: Перевірка коректної обробки сервером запиту до неіснуючого/видаленого ресурсу. Очікуваний результат — повернення статус-коду 404 Not Found.
<img width="1204" height="724" alt="image" src="https://github.com/user-attachments/assets/376b1e54-91e4-4aed-9bdb-77a65cc4d77f" />
