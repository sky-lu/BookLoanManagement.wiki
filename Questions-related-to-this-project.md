## 1. The difference between Blazor Server and Blazor WebAssembly.
### WebAssembly Hosting Model
WASM runs in the browser on the client.
The first request to the WASM application downloads the CLR, Assemblies, JavaScript, CSS (React and Angular work similar).
It runs in the secure WASM sandbox.
The Blazor Javascript handler accesses the DOM (Document Object Model).
### Server Hosting Model
The C# code runs on the server.
Javascript hooks are used to access the DOM.
Binary messages are used to pass information between the browser and the server using SignalR.
If something is changed the server sends back DOM update messages.
### Conclusion
Blazor Server and WebAssembly application both have their advantages and disadvantages. If you want to serve a large number of users and don’t have secret code running, use WASM. It also offers offline support. Use Blazor Server if you need fast loading of the first page or if you have sensitive code that you don’t want to send to the browser.

## 2. EF Core add - migration "build failed".
If you have two projects in your solution as Project A and Project B. If Project A is not successful build and then Project B data migration will fail. 
So when you do "update-database", you should make sure that all projects are built successfully!

## 3. Data seeding
[Data Seeding](https://docs.microsoft.com/en-us/ef/core/modeling/data-seeding) is the process of populating a database with an initial set of data.

There are several ways this can be accomplished in EF Core:

* Model seed data
* Manual migration customization
* Custom initialization logic

## 4. GUID in C#
GUID : Global Unique Identifier. A GUID is a 128-bit integer (16 bytes) that can be used across all computers and networks wherever a unique identifier is required. Such an identifier has a very low probability of being duplicated. `Guid.NewGuid()`to initialize a new instance of the Guid structure.

## 5. Interface vs Abstract class
An abstract class allows you to create functionality that subclasses can implement or override. An interface only allows you to define functionality, not implement it. And whereas a class can extend only one abstract class, it can take advantage of multiple interfaces.

## 6. Unit of work in the repository pattern
[Unit of work explanation](https://www.c-sharpcorner.com/UploadFile/b1df45/unit-of-work-in-repository-pattern/)

## 7. HttpContext
A HttpContext object holds information about the current HTTP request. ... Yes each time it is created it creates a server current state of a HTTP request and response. It can hold information like, Request, Response, Server, Session, Item, Cache, User's information like authentication and authorization and much more.

## 8. ??= Operator
Available in C# 8.0 and later, the null-coalescing assignment operator ??= assigns the value of its right-hand operand to its left-hand operand only if the left-hand operand evaluates to null. The ??= operator doesn't evaluate its right-hand operand if the left-hand operand evaluates to non-null.

## 9. What does NewTonSoft json package do
This package adds support for formatting and content negotiation to System. Net. Http. It includes support for JSON, XML, and form URL encoded data.
