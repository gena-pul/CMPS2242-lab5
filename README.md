Validation Lab
Name: Genevieve Pulido
CMPS2242

This project demonstrates JSON validation in a Go API.
Steps Completed:

    Read the validation slide deck.
    Created a small Go API to test the validation code.
    Used curl to test requests and observe validation behavior.

Purpose:

    readJSON checks structural correctness of incoming JSON (valid syntax, correct types).
    Validator checks business rules (required fields, allowed values, etc.).

Both are needed so the API only processes valid and meaningful data.
Run the Server

go run .

Server starts on:

http://localhost:4000

Test with curl

Invalid request:

curl localhost:4000/students -H "Content-Type: application/json" -d '{"name":"","programme":"","year":9}'

Valid request:

curl localhost:4000/students -H "Content-Type: application/json" -d '{"name":"Anna","programme":"BSc CS","year":3}'

Invalid data returns validation errors.
Valid data returns a 201 Created response with the student object.