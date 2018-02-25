# 1. Cross validation
K-fold Cross Validation

K折交叉验证，我们每次的测试集将不再只包含一个数据，而是多个，具体数目将根据K的选取决定。比如，如果K=5，那么我们利用五折交叉验证的步骤就是：

1.将所有数据集分成5份

2.不重复地每次取其中一份做测试集，用其他四份做训练集训练模型，之后计算该模型在测试集上的MSE_i

3.将5次的MSE_i取平均得到最后的MSE

![](https://pic4.zhimg.com/80/v2-fcb843dd06c15a515d03a543864bbb77_hd.jpg)

不难理解，其实LOOCV是一种特殊的K-fold Cross Validation（K=N）。再来看一组图：
![](https://pic1.zhimg.com/80/v2-daf077823e7faa57c6f4014389fe12b9_hd.jpg)

每一幅图种蓝色表示的真实的test MSE，而黑色虚线和橙线则分贝表示的是LOOCV方法和10-fold CV方法得到的test MSE。我们可以看到事实上LOOCV和10-fold CV对test MSE的估计是很相似的，但是相比LOOCV，10-fold CV的计算成本却小了很多，耗时更少。
