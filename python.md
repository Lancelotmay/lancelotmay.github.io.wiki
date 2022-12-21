[[async programming]]

- ## How to handle big binary file
  
- In python3
    - open file with parameter "b", will read it as bytes object.
    - Open file with parameter "t", will covert all reading data to string object. It means more computing power

- It means, a file is opened as binary file, readline() will return a data of bytes type

- But, but, but if you refer to a char of the bytes type, for example: `c = line[i]`, then, c would be int type

```python
f = open("filename", 'rb+')
line = f.readline() # line would be bytes type ecause the file opend as binary
if line[1:3] == "??".encode("ascii"):
      print("it is bytes type")
c = line [1] # c will be int
if c == ord("a"): # to test whether c is "a", need to covert "a" to int
    print("How crazy it is!")
```

- To compare the char with a normal char, must covert it to a int type

- How crazy it is!

- ## Pandas
  
- create empty dataframe, filled with NaN:

```python
  epoch = pd.DataFrame(columns=["UTC","lat","lon","EW","quality","acc"], index=range(8192))
```

- apend data of one dataframe after another dataframe(with same data structure):

```python
  epoch = pd.concat([epoch,epoch_temp[0:Index]], ignore_index=True)
```

- get data of a line(row), there are two ways:

```python
  temp = epoch.iloc[Index]["UTC"]
  temp = epoch.[Index:Index]["UTC"]
```

### how to generate test vector

```python
import numpy as np
np.random.seed(10) # set random seed for repeating 
# generate 1000 int numbers between -1000 ~ 1000, Python treat it as [-1000,1000), to inlcude 1000, must change it to 1001
a = np.random.randint(-1000, 1001, size = 100)
np.random.randint(-1,2,(3,4)) # 3x4 integer between [-1,1]
```
