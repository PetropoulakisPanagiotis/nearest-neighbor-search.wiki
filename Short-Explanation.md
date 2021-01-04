* Lsh: L hash tables. 
* Hypercube: a hypercube structure maps each vector with a vertice.

## Lsh Euclidean Search
![alt text](https://github.com/PetropoulakisPanagiotis/neighbors-problem/blob/master/images/h_euclidean.png) <br /> <br />
![alt text](https://github.com/PetropoulakisPanagiotis/neighbors-problem/blob/master/images/hash_table_euclidean.png)

## Lsh Cosine Search
![alt text](https://github.com/PetropoulakisPanagiotis/neighbors-problem/blob/master/images/h_cosin.png) <br /> <br />
![alt text](https://github.com/PetropoulakisPanagiotis/neighbors-problem/blob/master/images/lsh_cosin.png)

## Hypercube Search
![alt text](https://github.com/PetropoulakisPanagiotis/neighbors-problem/blob/master/images/hypercube.png)

# Hyperparameters
* L: Number of hash tables
* K: Number of hash functions
* W: Window size for euclidean metric. This value should be close to the real nearest neighbor.
* Coefficient: Defines the table size of each hash table. Table size = n(number of data points) x coefficient(< 1)

## Αcknowledgements
Ioannis z. Emiris Professor @ Department of Informatics & Telecommunications <br />
National and Kapodistrian University of Athens that let me to use his slides<br />
Webpage: http://cgi.di.uoa.gr/~emiris/index-eng.html