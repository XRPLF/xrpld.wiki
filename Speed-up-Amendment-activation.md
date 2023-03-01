In the XRPL protocol, absent any exceptional measures, the fastest a given Amendment can activate is two weeks. This is due to the two-week delay between an Amendment reaching Majority and when it is Activated.

For testing purposes, it is necessary to accelerate Amendment activation on a private or parallel network. For example, you may want an Amendment to activate in 1 hour.

The parameter is set here: https://github.com/XRPLF/rippled/blob/develop/src/ripple/protocol/SystemParameters.h#L83-L84

This can be set in the `rippled.cfg` config file with `[amendment_majority_time]`.

The format must be: `[0-9]+ [minutes|hours|days|weeks]`