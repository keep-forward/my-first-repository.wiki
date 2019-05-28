1、np.newaxis:
    >>import numpy as np
    >>a = np.arange(0,5);  生成一维数组[0 1 2 3 4 5] 
    >>a.shape,输出:(5,)
    如何输出：（5,1）呢？
    >>b = np.arrange(0,5)[:,np.newaxis];  
    b 输出为：
    [[0],
     [1],
     [2],
     [3],
     [4]]
    >>b.shape, 输出为：（5,1）
    总结：使得选取部分的数据增加一个维度。如将原本的(5,)移到行上，然后增加一列。延伸：np.random.rand(4,4)[:,np.newaxis]结果？

2、argsort()函数：将元素从小到大排列，提起对应的索引输出结果即为函数的结果
    >>y = np.array([1,5,3,-2,10,8]).argsort(); 结果为：y = array([3, 0, 2, 1, 5, 4], dtype=int32)
    >>np.array([1,5,3,-2,10,8]).argsort()[3]; 结果为：1;即y[3]
    >>np.array([1,5,3,-2,10,8]).argsort()[-2]; 结果为：5;即y[-2]