# Realtime Paged Data Exchange Beta Wiki

This "Beta" wiki contains features pending addition to the core specification that are still being tested in the wild. They are fit for initial implementation, and some have been transferred here from the original specification in order to focus the specification on the core feature set.

Please use [issues](https://github.com/openactive/realtime-paged-data-exchange/issues) on this repository for discussions and suggestions related to Beta features. Initial suggestions will be considered within issues before a more complete specification is created within Beta.

## Transport

These transport options cover different levels of complexity and data volume. Note that in all cases polling must be implemented to support a full cache refresh and data download.

In the case of real time transport failure, a production client implementation can fall back to polling.


Transport Options              | Advantages                                                                                              | Disadvantages                                                                       | Primary Use Case
------------------------------ | ------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | --------------------------------------------------------------------------------
[[Polling]] (Near real-time)      | Simple to implement for System 1, can scale cheaply via CDN, near real-time                                                                                    | Requires System 2 to build harvesting infrastructure | Full cache refresh, near real-time sync, high volume implementation
[[Webhooks]] (Real-time)           | Allows for real-time, uses standard REST interface | Uses many high-latency connections                                                  | Basic implementation
[[Server-Sent Events]] (Real-time) | Optimisation over webhooks as uses one connection, so can handle higher volume                          | Requires additional libraries                                                       | High volume implementation
[[AMQP]] (Real-time)               | Pages can be handed off to the queue to facilitate even higher volume than Server-Sent Events           | Requires additional infrastructure                                                  | Very high volume implementation