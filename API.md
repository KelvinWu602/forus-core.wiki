This is the API documentation for service provided by Forus Core.

# Endpoints for Forus Forum (Frontend)

## **GET**
* /message

The 

|Parameter|Type|Description| 
|------|------|--------|
|keys |Array[Record.id]| |


## **POST**
* /postMessage

Call this endpoint when sending out a message

|Parameter|Type|Description| 
|------|------|--------|
|id |uint64| It is the message ID |
|payload|bytes|It is the message body|

|Return|Description|
|------|-----------|
|200| OK |
|400| Error due to invalid message byte length|
|409| Error as the ID is used. Resend with another ID|
|500| Internal server errors and the message is failed to deliver. Needs retry|

* /join-cluster

Call this endpoint when sending out a message

* /leave-cluster

Call this endpoint when sending out a message

# Endpoints for Backend Internode, Interlayer communication

## **GET**
* query_path

return a list of path info that a node has connected to

|Parameter|Type|Description| 
|------|------|--------|
|public_key | | It is the node's public key |

|Return|Description|
|------|-----------|
|public_key| public key of the next-hop node, for later encryption |
|paths| array of path |

Path has the following structure:
|Parameter|Type|Description| 
|------|------|--------|
|encrypted_tree_id| | It is the UUID of the anonymous tree that the path belongs to, encrypted with request params.|
|next| | It is the IP of the next-hop node with respect to the respondent.|
|next2| |  It is the IP of the next-next-hop node with respect to the respondent.|
|proxy_public_key| | It is the public key of the proxy node of this path.|


## **POST**
