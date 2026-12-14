# 并行处理

> 原 notebook：[parallel.ipynb](https://github.com/IsshikiHugh/LearningHumans/blob/main/notebooks/parallel.ipynb) · [返回目录](README.md)

有时我们需要并行化代码来节省时间。

由于 `concurrent.futures.ProcessPoolExecutor()` 在 Jupyter Notebook 中无法使用，具体实现放在 Python 文件中。该 Python 文件的内容如下：

```python
import time
import random
import joblib

def do_work(i):
    # sleep for random time, but all shorter than 1s.
    random.seed(i)
    sleep_time = random.random()
    print(f'{i}: sleep {sleep_time:.2f}s...')
    time.sleep(sleep_time)
    print(f'{i}: awake!')
    return i

def main():
    results = joblib.Parallel(n_jobs=5)(joblib.delayed(do_work)(i) for i in range(10))
    print(f'Gathered results: {results}')
```

```python
from parallel import *
main()
```

**输出：**

```text
0: sleep 0.84s...
1: sleep 0.13s...
2: sleep 0.96s...
3: sleep 0.24s...
4: sleep 0.24s...
1: awake!
5: sleep 0.62s...
3: awake!
6: sleep 0.79s...
4: awake!
7: sleep 0.32s...
7: awake!
8: sleep 0.23s...
5: awake!
9: sleep 0.46s...
0: awake!
8: awake!
2: awake!
6: awake!
9: awake!
Gathered results: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
```

如你所见，它们并行运行，并按顺序返回结果。
