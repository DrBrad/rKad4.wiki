Creating your first project
-----

This will allow you to join an already running Kademlia Node
```rust
let kad = Kademlia::new();
kad.join(6881, SocketAddr::new(resolve_hostname("HOSTNAME").unwrap(), 6881)).unwrap();

fn resolve_hostname(hostname: &str) -> Result<IpAddr, std::io::Error> {
    let addresses: Vec<SocketAddr> = (hostname, 0).to_socket_addrs()?.collect();
    let ip_addresses: Vec<IpAddr> = addresses.into_iter().map(|addr| addr.ip()).collect();
    Ok(*ip_addresses.get(0).unwrap())
}
```

This will allow you to become a genesis for a network.
```rust
let kad = Kademlia::new();
kad.bind(6881);
```

Node Information
-----
Here is how you can get node information from Kademlia

```rust
kad.get_routing_table().lock().unwrap().get_derived_uid(); //GETS DERIVED UID
kad.get_routing_table().lock().unwrap().get_consensus_external_address(); //GETS THE ADDRESS BASED ON WHAT OTHER NODES RESPOND WITH (COULD BE LOCAL IF ALL NODES RESPOND WITH LOCAL IP)
```

UPnP port forwarding
```rust
kad.get_upnp().forward(6881);
```

Secure UID Requirement
-----
Requiring Secure UID. By default Secure UID is set to true.

```rust
kad.get_routing_table().lock().unwrap().set_secure_only(false); //DISABLES SECURE UID REQUIREMENT
```

Bogon Packet Checks
-----
For local networks and testing make sure to enable Bogon.

```rust
kad.get_routing_table().lock().unwrap().set_allow_bogon(false); //ALLOWS BOGON PACKET SENDING AND RECEIVING
```

Sending Message
-----
Here is an example of how to send a request.

```rust
let mut request = FindNodeRequest::default();
request.set_destination(/*SocketAddress*/);

self.server.lock().unwrap().send_with_callback(&mut request, Box::new(PingCallback::new(self)));

pub struct PingCallback {
    kademlia: Box<dyn KademliaBase>
}

impl PingCallback {

    pub fn new(kademlia: &dyn KademliaBase) -> Self {
        Self {
            kademlia: kademlia.clone_dyn()
        }
    }
}

impl ResponseCallback for PingCallback {

    fn on_response(&self, event: ResponseEvent) {
    }

    fn on_error_response(&self, event: ErrorResponseEvent) {
    }

    fn on_stalled(&self, event: StalledEvent) {
    }
}
```