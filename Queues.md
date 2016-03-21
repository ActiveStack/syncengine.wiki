The Active Service uses a variety of message queues to communicate to and from the gateway.  The majority of them have the same use but there are a few that have unique uses. Here is the list and the listeners that subscribe to them.

All Sync, Auth and client communication is done through the following queues. But they are all treated the same.  They are subscribed to by the `com.percero.amqp.PerceroAgentListener` message listener and it will route the message according to it's type.  

* authenticateOAuthCode
* authenticate
* reauthenticate
* authenticateOAuthAccessToken
* authenticateUserAccount
* getAllServiceProviders
* getRegisteredApplication
* getRegAppOAuths
* getOAuthRequestToken
* getServiceUsers
* logoutUser
* testCall
* validateUserByToken
* disconnectAuth
* create
* update
* processTransaction
* connect
* reconnect
* hibernate
* upgradeClient
* getChangeWatcher
* disconnect
* logout
* findById
* findByIds
* findByExample
* countAllByName
* getAllByName
* runQuery
* runProcess
* putObject
* removeObject
* createObject
* searchByExample
* delete
* updatesReceived
* deletesReceived
* getAccessor
* getHistory
