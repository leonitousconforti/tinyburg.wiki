# Authentication

All network requests to Nimblebit's servers require authentication that mostly follows the same pattern:

```
endpoint/playerId/salt/hash
```

Where the endpoint is something like:

-   /register/tt/
-   /verify_device/tt/
-   /register_email/tt/
-   /sync/pull/tt/
-   /sync/push/tt/
-   /sync/current_version/tt/
-   /raffle/enter/tt/
-   /raffle/enter_multi/tt/
-   /raffle/entered_current/tt/
-   and so on...

The playerId is just the alpha-numeric case-insensitive string that is your playerId - you can find it in the cloud sync settings menu. The salt is a randomly generated 32 bit signed integer which is regenerated on every new request. And the hash is a md5 hash which follows the pattern bellow most of the time

"tt/" + playerId + "/" + salt + playerSs + secretSalt

Concatenate that string and take the md5 hash of that to use as the last part of the request. You will notice that there are two parts in the hash that are not seen anywhere else - the playerSs and the secretSalt. The playerSs (player secret salt I call it) is a UUIDv4 string that is paired to your playerId, if you don't have the right playerId playerSs pair then the authentication will fail. You can think of your playerSs as a password. Your device knows your playerSs as well as the server, but no one else. Because of the nature of UUIDv4, it is impossible to brute force this parameter and it will have to be obtained some other way. The secretSalt is a 100+ long randomly generated string of characters, numbers, and symbols, that is used as a basic authentication key in every request. Because it is so long and because it ranges from characters to symbols to numbers it will not be brute forced. See the [Reverse engineering game source code](./ReversingGameSourceCode.md) as well as the [Reverse engineering nimblebit APIs](./ReversingNimblebitApis.md) docs as to how I obtained the value of the secret salt. Also read the [Using the auth proxy](./AuthProxy.md) docs to learn how to use the tinyburg authentication proxy to set the authentication headers automatically for you.

## Obtaining your playerId and playerSs pair

Your playerId playerSs pair is only every sent to your device on two occasions - this is to ensure that no one else but the server and you know it. They are sent to your device when:

1. You have just downloaded the app and open it for the first time ever. The game is not associated with a playerId playerSs pair yet so it requests a new pair from the sever. A completely new playerId and playerSs is generated and returned by the server. The pair is stored in persistent storage on your device (or on the google play games or apple game center or what not). If you were to delete the app and then re-download it, the game would detect the old keys on your device so it would not request a new user.
2. Nimblebit has implemented their own cloud sync - this is separate form just logging in with the same appleID or google account. Nimblebit's cloud sync allows you to assign you account to an email address and then login with that same email address on any other device. Nimblebit will send you an email with a verification code to confirm that you have just signed in on a new device and once you input that verification code in game you have your save game back.

Scenario #1 is not a viable option for obtaining the keys because we would have to have watched the network requests as the account was being created, which we can't because it already happened, or we would have to find someway of accessing the storage on your device and finding the particular file where TinyTower saves this data. While it is technically possible, it is simply not feasible to pull off on all devices, as some devices might require root privileges to access certain files (I'm not entirely sure as I did not look into this because there is an easier way).

We can, however, take advantage of scenario #2 to obtain your playerId playerSs pair. When you login to a new device through cloud sync, the new device doesn't know what your playerId playerSs is - it knows what the previous players keys were but it doesn't know your new ones. Thus, the server sends your keys to the new device so that it can make game requests. We can capture that response by impersonating being a new device. The authentication workflow goes like this:

1. The tinyburg library impersonates being a new device
2. The tinyburg library makes a request that it would like to sign in to a new cloud sync save game - your cloud sync save.
3. You will receive an email from Nimblebit cloud sync with a verification code to finish the sync process
4. You will have to enter that verification code to the tinyburg library at which point it will send it off to Nimblebit to prove that you authorized this new sync sign in.
5. Nimblebit will send back your playerId and playerSs (as it still thinks that we are a new device trying to sync your cloud save) and tinyburg will save that for future requests

None of this is possible without the player's consent - no one can simply login to your cloud sync. You will be sent an email from Nimblebit with the verification code and if you choose not to provide the verification code then things just won't work. This library can not just get into anyone's cloud sync.

In step #2 of the authentication workflow we have to make a request to Nimblebit's servers pretending to be a device. However, if you remember from before, all requests require a playerId playerSs pair and this one is no different. This is where 'burn bots' come in. A burn bot is simply an account that has been purposefully compromised by having its playerId playerSs pair documented. There is a json file called [more-burnbots](../more-burnbots.json) at the root of the project which contains 4 accounts that have been compromised for this purpose. This is only possibly by watching the network requests made during a new account creation. With the help of the burn bot, we are able to make the required requests to obtain your playerId playerSs pair.