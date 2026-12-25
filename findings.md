# Day 7 findings

Name:
Mentor:

## Part 1: Requests and responses

| # | Method | URL | Status code | What came back (one line) |
|---|---|---|---|---|
| 1 | GET | `/products` | | |
| 2 | GET | `/products?category=fashion` | | |
| 3 | GET | `/products/P103` | | |
| 4 | GET | `/products/p103` | | |
| 5 | GET | `/products/P999` | | |
| 6 | GET | `/price-table/P103?qty=3` | | |
| 7 | GET | `/price-table/P103?qty=three` | | |
| 8 | POST | `/products/P106` | | |
| 9 | POST | `/products/P106` (again) | | |
| 10 | POST | `/products/P107` | | |
| 11 | PUT | `/products/P103` (full body) | | |
| 12 | PUT | `/products/P103` (price only) | | |
| 13 | PATCH | `/products/P101` | | |
| 14 | DELETE | `/products/P106` | | |
| 15 | DELETE | `/products/P106` (again) | | |

1. In request 2, is `category=fashion` a path parameter or a query parameter? How can you tell?
2. Requests 8 and 9 send exactly the same thing. Why are the status codes different?
3. Requests 12 and 13 both send only a price. Why does one fail and the other work?
4. Request 7 gives 422 and request 10 gives 400. Both are client mistakes. What's the difference between them?
5. What changed when you ran request 1 again after request 13?

## Part 2: Inside a request and a response

1. In the **Curl** box of a POST request, write down the method, the URL, one header and the body.
2. What is the first line of the `curl -i` output? What are its three parts?
3. What is the `content-type` of the response? What does it tell the client?
4. What status code did `DELETE /products` give, and why?
5. Copy one line from the server's log and point out the method, the path and the status code.
6. In the browser's Network tab, what is the **Request Method** and **Status Code** of `/products/P103`?
7. `/products/P999` and `/productz` are both 404. Who wrote each message, and why are they different?

## Part 3: Exploring FastAPI

1. What does `--reload` do?
2. What is the difference between `/docs` and `/redoc`?
3. What is `/openapi.json`, and how is it related to `/docs`?
4. How does FastAPI decide whether a function parameter is a path parameter or a query parameter?
5. What happens if a query parameter has no default value and the URL doesn't include it? (Try `/search` with no `q` after you build Task 2.)
6. Write one thing you found in the FastAPI documentation that we didn't cover in class.
