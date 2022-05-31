## Key components
 
### 1. Executor
- A single entity encapsulating all necessary data to perform batch processing
- It exposes two methods Run & Aggregate
### 2. Batch Unit
- Independent unit which will perform common batch steps on a portion of data
- Batch Unit is an interface of functions Compute & GetResult
### 3. Rungroups:
- A group of goroutines running batch units concurrently
- It comes with a complete lifecycle manager, interrupting other routine on any single failure


## Diagrammatic representation
![image](https://user-images.githubusercontent.com/16426847/171143630-0a349a86-295b-471f-ad51-bf08c837bc67.png)

