On February 1, 2021, all Testnet validators were updated to 1.7.0-rc1. On Rebruary I see that we've upgraded all our Testnet validators to 1.7.0-rc1. So, we have 3 new amendments that just gained majority on Testnet. This one is TicketBatch, and the others are fixSTAmountCanonicalize and FlowSortStrands, respectively. We should probably veto these amendments for now, since our stated policy is to keep Testnet mostly in-line with Mainnet in terms of features/amendments. (Of course, it will be good to have these amendments enable on Devnet asap, for testing purposes)
ballot botballot bot
EnableAmendment
{
  "Account": "rrrrrrrrrrrrrrrrrrrrrhoLvTp",
  "Amendment": "955DF3FA5891195A9DAEFA1DDC6BB244B545DDE1BAA84CBB25D5F12A8DA68A0C",
  "Fee": "0",
  "Flags": 65536,



Elliot Lee:spiral_calendar_pad:  1 day ago
References: Amendment ID -> tx
3D442D275D611ED068CE2CC154FF9E0CAFA7545777CD0AFAEB4B19301AED071C -> https://testnet.xrpl.org/transactions/3D442D275D611ED068CE2CC154FF9E0CAFA7545777CD0AFAEB4B19301AED071C/simple
4D588AC1D5ED5E3D679D6D1A80AE21522CDFC71FA38A1CE3DA664AD4DEF6A8A0 -> https://testnet.xrpl.org/transactions/4D588AC1D5ED5E3D679D6D1A80AE21522CDFC71FA38A1CE3DA664AD4DEF6A8A0/simple
A536072751B0C68C1F6BF0E54CF8FDA94164CE6CAE3D2AE6B410D2D4570514B9 -> https://testnet.xrpl.org/transactions/A536072751B0C68C1F6BF0E54CF8FDA94164CE6CAE3D2AE6B410D2D4570514B9/simple




Elliot Lee:spiral_calendar_pad:  1 day ago
Do we have any docs/specs for these amendments? I know can look at the PRs (e.g. PR for FlowSortStrands) but that's not easy to grok and figure out the implications/effects

Carl Hua  1 day ago
Tickets we do have a spec in the spec repo. fixSTAmountCanonicalize is a fix.

Carl Hua  1 day ago
@mdoshi please make sure we veto these so they are not accidentally activated.
:+1:
1
:done:
1


Scott Determan:slack_call:  1 day ago
fixSTAmountCanonicalize fixes two issues in STAmountCanonicalize, both dealing with native amounts represented with exponents. While most of the time native amount don't have exponents, some code does do this. The first issue was native amounts with large exponents can take a long time to run. This could be used to purposely slow down rippled. The second was incorrectly detecting overflow, where a large amount would overflow to zero without flagging an error.
FlowSortStrands is an optimization in the payment engine. The payment engine always uses the payment path that gives the best quality from it's set of paths. In the old code, it would simulate a payment through each of the path and pick the one with the best quality. With this fix, we find a "theoretical quality" for each path without actually making a payment. We always use the path with this best quality. This makes the payment engine much faster in some cases, and mitigates a potential DOS attack. It also helps a rare situation where "dust" offers with bad quality could block good payment paths.
:+1:
2


Rome Reginelli  1 day ago
There are docs for Tickets in a branch of the dev portal repo. I will add descriptions of these other amendments soon. Thanks for the descriptions, @scott.determan
:+1:
1


Manoj Doshi  1 day ago
Ive vetoed these amendments on the testnet @elliot and they are already enabled on the devnet
:+1:
1


Manoj Doshi  23 hours ago
@elliot will the bot inform us that these amendments have lost majority? or we dont support that feature? (edited) 

Elliot Lee:spiral_calendar_pad:  6 hours ago
The bot will inform us. (unless there is a bug in it)



