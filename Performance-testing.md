# Performance testing of on-card operations

## Key classes (AESKey, DESKey...)
* Tested methods: setKey, getKey, clearKey
* Repeats: whole on-card operation
* Input lengths: not used
* Result: single time value (possibly extended by histogram of values - repeat of test multiple times)