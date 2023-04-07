## Permutations 

Permutations are defined via dictionaries:

```python
In [1]: 
p = Permutation({1:2, 2:3, 3:1, 4:5, 5:4, 6:6})
p

Out[1]: (4 5)(1 2 3)
```

The cycle decomposition is computed automatically. Properties like the order and sign of a permutation are (currently) implemented as attributes of the `Permutation` class:

```python
In [2]: p.order
Out [2]: 6

In [2]: p.sign
Out [2]: -1.0
```