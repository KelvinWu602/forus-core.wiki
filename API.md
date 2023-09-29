This is the API documentation for service provided by Forus Core.

Endpoints for Forus Forum (Frontend):

## **GET**
* /message

The 

|Parameter|Type|Description| 
|------|------|--------|
|keys |Array[Record.id]| |


## **POST**
* /message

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


