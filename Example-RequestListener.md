Creating your own event listener
-----

You will first need to create an EventListener. Here is an example of how to create one.

```rust
let kad = Kademlia::new();
kad.get_server().lock().unwrap().register_request_listener("ping", Box::new(move |event| {
    //THIS WILL ONLY BE TRIGGERED BY PING REQUEST
}));
```