You can run a rippled server on the [XRP Test Net](https://developers.ripple.com/xrp-test-net-faucet.html) by connecting to, and trusting, Ripple's testnet nodes.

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

### Error: noNetwork

- In `rippled.cfg`, remove the `[validators]` and `[validation_quorum]` stanzas.

### Distributions outside Ripple

- docker: xrptipbot/rippled

### Cloud Hosting Options

- AWS
- Google Cloud
- DigitalOcean
- packet.net
