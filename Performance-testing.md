# Performance testing of on-card operations

General principles:
* Operations over RAM-allocated arrays (unless specifically targeted to EEPROM)
* Time measured on PC side - therefore communication costs also included. Can be mitigated either by enough repetitions of measured operation (so communication cost is negligible) or two runs with separate number of repetitions are used and subtracted for time computations
* Some operations are independent of input data length (e.g., AESKey.setKey()) - presented result is average, min and max value. Alternatively, histogram of measured values is produced for operations with high deviations of values from average (e.g., KeyPair.genKeyPair() for RSA). 
* Some operations are dependent on input data length (e.g., Cipher.doFinal()) - presented result is graph with X-axis being data length (for operations with short underlying blocks (e.g., AES) 0-256 bytes, for operations with bigger underlying blocks 0-1024B) and Y being time required (on single operation)


## Key classes (AESKey, DESKey...)
* **Tested methods**: setKey(), getKey(), clearKey()
* **Repeats:** whole on-card operation (TEST_SETTINGS.numRepeatWholeOperation)
* **Input lengths:** not used
* **Result:** avg, min, max time value (possibly extended by histogram of values)

## Cipher class (ALG_DES_CBC_NOPAD)
* **Tested methods**: init(), update(), doFinal()
* **Repeats:** whole on-card operation (TEST_SETTINGS.numRepeatWholeOperation - e.g., repeat of whole encryption with multiple Cipher.update() and one Cipher.doFinal()), measured suboperation repeated (TEST_SETTINGS.numRepeatSubOperation - e.g., Cipher.update())
* **Input lengths:** multiple lengths according to underlying algorithm block length 
* **Result:** graph of data length dependency