here is my learnings about nosql and sql and why i think sql should've been the way to go.



all your data is big blob in nosql. so info retrieval and insertion is pretty straightforward. 

**but do we have to insert all the fields, when we have to just add or delete maybe a city name for the user

and if you dont have the data, that property does not exist in the json doc.

so the schema is very flexible, and easily changeable. that means some properties can exist for old users, for the new users, it may not. that is totally fine. 

getting intelligent data and finding metrics is better in nosql because it's made for **aggregations**.


cons
- data may not be consistent across users
- not built for updations, update = delete + insert
- no ACID




person scans a qr code, a form comes up, gives details 