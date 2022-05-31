![image](https://user-images.githubusercontent.com/16426847/171126216-701478a8-b702-4a69-bdb2-3b86e3499281.png)

## Creation/Initialization
- Creation stage will cover initializing required set values to proceed for batch processing.
- This includes deciding the strategy of dynamic sizing or fixed sizing of batches.
- Depending on the strategy, key variables such as batchSize, number of batches can be set.

## Customization in Computation & Aggregation
- Computation(Stage 2) & Aggregation(Stage 3) totally depend on the use cases and need to have independent implementation. 
- Computation can be described as a function of batch, whereas aggregation is the combination of all batch results. 
- There should be a way to specify a common method signature for Computation, however, its implementation may vary case to case. 
- **batchproc** leverages the interface in golang to achieve this purpose. 
- For user- specific aggregation, golang’s feature of treating functions as values is utilized.
 


