* 初始化网络
```
#include "caffe/caffe.hpp"
using namespace caffe;

char *proto = "deploy.prototxt";
Phase phase = TEST;
Caffe::set_mode(Caffe::GPU);
Caffe::SetDevice(0);

boost::shared_ptr<Net<float> > net(new caffe::Net<float>(proto, phase));
```

* 加载已训练好的模型
```
char* model = "bvlc_reference_caffenet.caffemodel";
net->CopyTrainedLayersFrom(model);
```

* 读取模型中的每层的结构配置参数
```
char* model = "bvlc_reference_caffenet.caffemodel";
NetParameter param;
ReadNetParamsFromBinaryFileOrDie(model, param);
int num_layers = param.layer_size();
for (int i = 0; i < num_layers; i++) {
  LOG(ERROR) << "Layer " << i << ":" << param.layer(i).name() << "\t" << param.layer(i).type();
  if (param.layer(i).type() == "Convolution:) {
    ConvolutionParameter conv_param = param.layer(i).convolution_param();
    LOG(ERROR) << "\t\tkernel size: " << conv_param.kernel_size()
               << ", pad: " << conv_param.pad()
               << ", stride: " << conv_param.stride();
  }
}
```

* 根据feature层的名字获取其在网络中的index
```
Note: Net 的 Blob　是指，每个层的输出数据，　即feature maps
unsigned int get_blob_index(boost::shared_ptr<Net<float>>& net, string str_query) {
  vector<string> const& blob_names = net->blob_names();
  for (unsigned int i = 0; i != blob_names.size(); i++) {
    if (str_query == blob_names[i]) {
      return i;
    }
  }
  LOG(FATAL) << "Unkown blob name: " << str_query;
}
```

* 读取网络指定feature层的数据
```
char* query_blob_name = "conv1";
unsigned int blob_id = get_blob_index(net, query_blob_name);
boost::shared_ptr<Blob<float>> blob = net->blobs()[blob_id];
unsigned int num_data = blob->count(); // n c h w
const float* blob_ptr = (const float*) blob->cpu_data();
```


* 根据feature层的名字获取其在网络中的index
```
Note: Net 的 Blob　是指，每个层的输出数据，　即feature maps
unsigned int get_blob_index(boost::shared_ptr<Net<float>>& net, string str_query) {
  vector<string> const& blob_names = net->blob_names();
  for (unsigned int i = 0; i != blob_names.size(); i++) {
    if (str_query == blob_names[i]) {
      return i;
    }
  }
  LOG(FATAL) << "Unkown blob name: " << str_query;
}
```

* 根据layer层的名字获取其在网络中的index
```
Note: Net 的 Blob　是指，每个层的输出数据，　即feature maps
unsigned int get_layer_index(boost::shared_ptr<Net<float>>& net, string str_query) {
  vector<string> const& layer_names = net->layer_names();
  for (unsigned int i = 0; i != layer_names.size(); i++) {
    if (str_query == layer_names[i]) {
      return i;
    }
  }
  LOG(FATAL) << "Unkown layer name: " << str_query;
}
```

* 读取指定layer的权重数据
```
//Note: 不同于net的blob是feature maps，layer的blob是指conv和fc等层的weight　和　bias
//Note: 获取梯度数据类似，将cpu_data -> cpu_diff
char* query_layer_name = "conv1"
const float* weight_ptr, *bias_ptr;
unsigned int layer_id = get_layer_index(net, query_layer_name);
vector<boost::shared_ptr<Layer<float>> > blobs = layer->blobs();
if (blobs.size() > 0) {
  weight_ptr = (const float*)blobs[0]->cpu_data();
  bias_ptr = (const float*)blobs[1]->cpu_data();
}


* 修改某层的weight数据
const float* data_ptr;
float* weight_ptr = NULL;
unsigned int data_size;
char* layer_name = "conv1"

unsigned int layer_id = get_layer_index(net, query_layer_name);
boost::shared_ptr<Net<float>>& blob = net->layers)[layer_id]->blobs()[0];
CHECK(data_size == blob->count());
switch (Caffe::mode()) {
  case Caffe::CPU:
    weight_ptr = blob->mutable_cpu_data();
    break;
  case Caffe::GPU:
    weight_ptr = blob->mutable_gpu_data();
    break;
  default:
    LOG(FATAL) << "Unknow Caffe mode";
}
caffe_copy(blob->count(), data_ptr, weight_ptr);
```

* 保存新的模型
```
char* weights_file = 'bvlc_reference_caffenet_new.cafemodel";
NetParameter net_param;
net->ToProto(&net_param, false);
WriteProtoToBinaryFile(net_param, weights_file);
```

