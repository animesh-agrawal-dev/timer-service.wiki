# Timer Service Documentation

## Supported Destinations:
* SQS
* Kafka
* API callback

# APIs
## Get all offset details:
* method: GET 
* Description: This API returns the current offset of each partition and also the last processed group_id
* path: api/v1/offsets/
* function: com.indmoney.INDtimer.api.ApiController#getOffsets

## Get particular offset details:
* method: GET 
* Description: This API returns the current offset of partition_id provided and also the last processed group_id in that partition.
* path: api/v1/offset/{partition}
* function: com.indmoney.INDtimer.api.ApiController#getOffset

## Get Message/Group details:
* method: GET 
* Description: This API returns information stored by timer service for a group_id.
* path: message/{group_id}/
* function: com.indmoney.INDtimer.api.ApiController#getMessage

 
## Post Event to Timer Service:
* method: POST 
* Description: This API is used to add messages to timer service. There are 3 main conditions in this API which are explained below.
* path: message/

* curl:
`
curl --location --request POST '<host>/api/v1/message/' \
--header 'Content-Type: application/json' \
--data-raw '{
    "group_id": "group_id", (optional) (required for clubbing events together)
    "payload": "payload", (required)
    "product_name": "product_name", (required)
    "destination_type": "sqs", (required)
    "destination": "destination", (required)
    "source": "source", (required)
    "source_id": "source_id", (required)
    "epoch": epoch_seconds (int), (required)
    "is_first_epoch": true, (optional) (default: use last epoch time provided for group_id)
    "metaInfo": { 
        "header": "abc"
    } (optional)
}'
`
* function: com.indmoney.INDtimer.api.ApiController#addMessage

* destination enum: 
* * SQS
* * KAFKA
* * API

* Condition 1: group_id is provided.

If group_id is provided then the system checks if the group_id already exists and then appends the payload at the end of the list of previous payloads. If it the first time then it creates a new entry with the provided group_id. Default behaviour is to use the epoch time in the last message received by the API. You can send in is_first_epoch as true to use the time of the first event received.

* Condition 2: group_id is provided. But the group is already produced.

If this condition arises, the System will by default throw an Error. A key force_update can be passed as true to force_update an already produced event with the new payload and make it be produced again with the now provided epoch time in epoch

* Condition 3: group_id is NOT provided.

In this case the system auto assigns a group_id and works exactly the same as when group_id is provided.