# API
* [FeathersJS with SocketIO](https://docs.feathersjs.com/clients/socket-io.html) to get things up and running quickly.
* [Feathers-reactive](https://github.com/feathersjs/feathers-reactive) could provide a clean interface to update the client's data.

# Event Queue

## Redis Based Solutions
One major advantage that going with a redis-backed queue, is the control over which deployment platform gets chosen. This route will allow us to deploy where-ever we want.

* [Bull Job Manager](https://github.com/OptimalBits/bull) looks to be a solid choice for the queue. It's api looks to be the cleanest, and could integrate well with FeathersJS/SocketIO to handle client requests. Supports delayed jobs, retries, job delays, etc. Also has three options for visualizing the job queue [here](https://github.com/Epharmix/Toureiro), [here](https://github.com/kfatehi/react-bull), and [here](https://github.com/ShaneK/Matador).
* [Kue](https://github.com/Automattic/kue) has the most github stars (5,164). There are pretty [easy to follow examples](https://medium.com/node-js-tips-tricks/implementing-a-job-queue-with-node-js-ffcfbc824b01#.wg7e1lb58) of Kue in use.
* [Redis Simple Message Queue (RSMQ)](https://github.com/smrchy/rsmq) is very light-weight, but lacks some interesting features that Bull and Kue have.
* [QRX](https://github.com/loku/qrx) is a RsJX patterned redis-backed queue. While RxJS observables would be a great pattern to learn, this looks to still be in active development, and not quite finished.
* Many others...

## AWS Simple Queue Service
Great features out of the box, but ties us to hosting on AWS and developing within/around the AWS ecosystem.

# Events
* userCreate - receives: {userName: [string], password: [string]}, returns: ?
* userChangePassword - receives: {userId: [string], oldPassword: [string], newPassword: [string]}, returns: ?
* walletGenerate - 
  * receives: {userId: [string], currency: [string]}
  * returns: {userId: [string], currency: [string], }
* walletTransferOut - receives: {currency: [string] (BTC||LTC||ETH), amount: [integer]}, returns: ?
* 