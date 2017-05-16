[mxnet.io](mxnet.io)
* symbol  
mxnet.symbol or mxnet.sym for short
```  
import mxnet as mx
a = mx.sym.Variable('a')
b = mx.sym.Variable('b')
c = a + b
(a,b,c)
d = a * b
e = mx.sym.dot(a,b)
f = mx.sym.reshape(d + e,shape(1,4))
g = mx.sym.broadcast_to(f,shape(2,4))
mx.viz.plot_network(symbol = g)
mx.viz.plot_newwork(symbol = g).view()  #会在当前文件夹下生成一个pdf
```
```
net = mx.sym.Variable('data')
net = mx.sym.FullyConnected(data=net, name='fc1', num_hidden=128)
net = mx.sym.Activation(data=net, name='relu1', act_type="relu")
net = mx.sym.FullyConnected(data=net, name='fc2', num_hidden=10)
net = mx.sym.SoftmaxOutput(data=net, name='out')
mx.viz.plot_network(net, shape={'data':(100,200)})
```
