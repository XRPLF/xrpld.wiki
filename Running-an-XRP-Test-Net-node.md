_([Documentation](https://developers.ripple.com/connect-your-rippled-to-the-xrp-test-net.html))_

Want to run rippled in testnet mode?

You can! Here's how to configure your server to connect to the [XRP Test Net](https://developers.ripple.com/xrp-test-net-faucet.html).

1. In `rippled.cfg`, change the `[ips]` stanza:
```
[ips]
r.altnet.rippletest.net 51235
```

2. Replace `validators.txt` with the following:
```
[validator_list_sites]
https://vl.altnet.rippletest.net

[validator_list_keys]
ED264807102805220DA0F312E71FC2C69E1552C9C5790F6C25E3729DEB573D5860
```

### Common Problems

#### Error: noNetwork

- In `rippled.cfg`, remove the `[validators]` and `[validation_quorum]` stanzas.

#### Unable to sync (server_state: "connected")

- When the server is stopped, delete the "peerfinder.sqlite" file.

#### Database problems / unable to sync

- Switch from rocksdb to nudb.