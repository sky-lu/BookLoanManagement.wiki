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
