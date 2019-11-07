# API REST routes : 
- 8080 (Client Service)
  - POST "/clients/"
  - GET "/clients/"
  - POST "/transactions/"
  - GET "/dump/"
- 8081 (Time Service)
  - GET "/"
  - POST "/"
- 9300 (Analyst Service)
  - GET "/api/healthcheck"
  - GET "/api/visualisations/"
  - POST "/api/visualisations/add"
  - POST "/api/visualisations/save"
  - DELETE "/api/visualisations/remove"
  - GET "/api/dashboards/"
  - POST "/api/dashboards/add"
  - POST "/api/dashboards/save"
  - DELETE "/api/dashboards/remove"
  - GET "/api/index-patterns/"
  - POST "/api/index-patterns/add"
  - POST "/api/index-patterns/save"
  - DELETE "/api/index-patterns/remove"

---

# Client Service
## POST "/clients/"
Adds a client to the bank registry
Body : a Client Object
```
{
 "firstName": firstName,
 "lastName": lastName,
 "city": city,
 "weight": weight,
 "height": height,
}
```
## GET "/clients/"
Returns all clients from the bank registry

## POST "/transactions/"
Adds a transaction to the bank registry
Body : a Transaction Object
```
{
 "accountID": accountID,
 "clientID": clientID,
 "amount": amount,
 "time": time
}
```

## GET "/dump/"
Gets a Json dump of the current state of the bank : all data !

---

# Time Service

## GET "/"
Returns a LocalDateTime of the current time known by this service.

## POST "/"
Allows to change the "current time" of this service by passing a LocalDateTime argument as body.