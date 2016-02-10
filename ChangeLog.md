# ChangLog


add another conv layer, ->0.3901

Now I add another drop between the two fc layer, but now I think I should count the total number of parameter inside a network, and use it as a tunning tool. 果然最后结果不好


在第二层，第三层之间，加了一个pooling， see what happens ----> 
1. reach 3.839 at 1600, good
2. 3.893, at 19000



在第三层layer上面加了dropout, 效果变好 ->0.35, 觉得网络整体容量大了，但还是出现了类似overfitting的情况，可能需要pooling或者继续drop


添加第三层layer, 16, 2, 不成功. 0.38->0.27




把第二层的conv kernal number 从8->32， 0.335->0.38, iterations > 10000, test acc going down.


Increase the first convolutional layer kernel size 3->5, good effect. 0.33-> 0.335, 一直保持较大



Dropout does work, increases the maximum test correction rate. And prevent overfitting.  从0.27-> 0.3+  and hold it to keep larger than 0.3






觉得现有问题是
- overfitting
- capacity
所以使用dropout+更多参数



使用RMSProp, 更快训练， 效果更好


增大weight decay, 效果一般


3层 conv net 不work


2层 conv net, 在训练集收敛一般2.0, 但test 0.27左右， 但问题是， 在2300 iterations左右， 达到最好test，之后下降到0.18


添加一层conv net， 能够在训练集收敛很好 0.9， 但test 很差 0.26


只用一层hidden+softmax, 训练极快，收敛， ceiling低


开始一点点解决这个问题， incrementally


尝试一下子3层复杂网络， 不成功