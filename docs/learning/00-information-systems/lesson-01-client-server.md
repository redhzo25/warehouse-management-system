# Lesson 01 — How an Information System Works

## Learning objectives

After this lesson, you should be able to:

- distinguish a client, a server and a database;
- describe a basic request/response cycle;
- explain why the user interface is not the same thing as the whole information system;
- identify which parts of a warehouse application participate when a user views stock balances.

## 1. The main components

A typical information system can be described through several cooperating components.

### Client

The client is the part a person interacts with. It may be a web browser, desktop application or mobile app.

In a warehouse system, the client displays screens, accepts user input and sends requests to the server.

### Server

The server receives requests, checks permissions and business rules, performs application logic and coordinates access to data.

For example, before returning a stock balance, the server may check whether the user is allowed to view that warehouse.

### Database

The database stores structured information that the application needs: items, warehouses, employees, receipts, issues and stock movements.

The database does not normally decide what screen to show. The application uses it to read and update persistent data.

## 2. A request/response cycle

Imagine that a warehouse employee opens the stock balance screen.

1. The user selects the stock balance screen in the client.
2. The client sends a request to the server.
3. The server identifies the user and checks access rights.
4. The server applies the relevant business rules.
5. The server requests the required records from the database.
6. The database returns the data to the server.
7. The server prepares a response.
8. The client displays the received information.

This is a simplified model. Real systems may include caches, API gateways, multiple services and other components.

## 3. Important distinctions

- The **client** is where the user interacts with the system.
- The **server** processes requests and applies application logic.
- The **database** stores and retrieves persistent data.
- The **user interface** is only one part of the complete system.
- A successful screen display does not by itself prove that the underlying data is correct.

## 4. Analyst's perspective

A system analyst should ask questions such as:

- What action does the user perform?
- What request should the client send?
- What data does the server need?
- Which business rules must be checked?
- Which database records are involved?
- What should happen if the data is missing or access is denied?
- What response should the client display?

These questions connect user needs with system behavior.

## 5. Practical exercise — warehouse stock balance

Describe, in your own words, what happens when a warehouse employee opens the stock balance screen.

Your answer must identify:

1. the client;
2. the server;
3. the database;
4. the information sent in the request;
5. the information returned in the response;
6. one possible error case.

Do not worry about using perfect technical terminology yet. Focus on explaining the sequence clearly.

## 6. Completion criteria

This lesson is complete when the learner can independently explain the request/response cycle and apply it to the warehouse stock balance scenario.

## Russian version

See [Lesson 01 — RU](lesson-01-client-server_RU.md).
