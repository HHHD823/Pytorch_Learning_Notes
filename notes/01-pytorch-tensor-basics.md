# PyTorch 张量（Tensor）基础

## 什么是张量
张量是 PyTorch 的核心数据结构，类似于 NumPy 的 ndarray，但可以在 GPU 上加速计算。

## 创建张量
```python
import torch

# 从列表创建
x = torch.tensor([1, 2, 3])
print(x)

# 创建全零张量
z = torch.zeros(2, 3)
print(z)