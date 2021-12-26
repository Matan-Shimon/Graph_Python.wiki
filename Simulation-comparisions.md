# Simulation of java results
node size | edge size | build | isConnected | center | transpose | shortest path | tsp
--- | --- | --- | --- | --- | --- | --- | ---
100 | 1,000 | 63 ms | 78 ms | 524 ms | 65 ms | 25 ms | 78 ms 
1,000 | 9,000 | 195 ms | 216 ms | 1.87 sec | 199 ms | 61 ms | 215 ms
10,000 | 100,000 | 616 ms | 767 ms | 204 sec | 775 ms | 568 ms | 3.5 sec
100,000 | 1,000,000 | 4.5 sec | 3.871 sec | - | 3.91 sec | 8.201 sec | 27.647 sec

# Simulation of python results
node size | edge size | build | isConnected | center | transpose | shortest path | tsp
--- | --- | --- | --- | --- | --- | --- | ---
100 | 1,000 | 37 ms | 92 ms | 402 ms | 1.5 sec | 86 ms | 140 ms
1,000| 9,000 | 62 ms | 157 ms | 24.888 sec | 94 ms | 142 ms | 1.16 sec
10,000| 100,000 | 429 ms | 1.874 sec | 2387 sec | 891 ms | 1.682 sec | 39.955 sec
100,000| 1,000,000 | 9.715 sec | 47.637 sec | - | 23.27 sec | 70.782 sec | 243.847 sec

# Graph comparison
![Comparison](https://github.com/Matan-Shimon/Graph_Python/blob/main/wiki_images/comparison.jpeg)