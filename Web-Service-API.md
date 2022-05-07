# Overview
The service provided the authentication that allows users to buy products from the grocery store.  

## Common definition
```python
Authentication: bearer access token
Content-Type: application/json
```

## Response Status Codes
| Status Code | Description |
|-------------|-------------|
| 200 OK | The HTTP requests success. |
| 201 Created | Successfully create a new resource. |
| 400 Bad Request | The server cannot process the request due to the Client error. |
| 401 Unauthorized | Users do not have any permission to access data. |
| 404 Not Found	| The requested resources are not found. |

# API examples
## get_all_products
```python
Request : GET /api/all_products
Header : Content-type: application/json
```
### Success Response
status code 200
```json
{
  [
    {
      "product_id": 1,
      "product": "Tea",
      "price": "20",
      "quantity": 1,
    },
    {
      "product_id": 2,
      "product": "Bread",
      "price": "100",
      "quantity": 12,
    }
  ]
}
```
## get_product_by_id
```python
Request : GET /api/products/{id}
Header : Content-type: application/json
Parameter : Enter id of products:(int)
```
### Success Response
status code 200
```json
{
    "product_id": 1, 
    "product": "Tea"
    "price":"20"
    "quantity":"1"
}
```
## get_customer_by_gender
```python
Request : GET /api/customers/{gender}
Header : Content-type: application/json
Parameter : Enter gender of customers:(str)
```
### Success Response
status code 200
```json
[
   {
    "id": 1, 
    "name": "John"
    "gender":"male"
    "member_rank":"gold"
    "product_id":"1"
   },
   {
    "id": 2, 
    "name": "Jenny"
    "gender":"Female"
    "member_rank":"bronze"
    "product_id":"5"
   }
]
```
## create_new_customer
```python
Request : GET /api/create_new_customer
```
##### Header: 
```python
Content-type: application/json
Authentication: bearer access token
```
##### Parameter:
```python
Enter id of customer:(int)  
Enter the name of the customer:(str)
Enter the gender of the customer:(str)  
Enter the member rank of the customer:(str)  
Enter the product id that the customer bought:(int)  
```
### Success Response
status code 201
```json
{
    "success": "true"
}
```