# Usage
## Convert Model
安装 MNN 模型转换工具
``` bash
pip install -i http://mirrors.aliyun.com/pypi/simple/ --trusted-host mirrors.aliyun.com aliyun-log-python-sdk
pip install -i http://mirrors.aliyun.com/pypi/simple/ --trusted-host mirrors.aliyun.com "MNN==3.1.3"
```
模型导出
``` python
from ultralytics import YOLO
model = YOLO(model='/mnt/quedoulin/github_code/ultralytics/official_model/yolov8n.pt')
model.fuse()  
model.info(verbose=True)  # Print model information
model.export(format='mnn')
```

MNN 源码编译
```bash
git clone https://github.com/alibaba/MNN.git
cd MNN
./schema/generate.sh
mkdir build && cd build
cmake -DMNN_BUILD_OPENCV=ON -DMNN_IMGCODECS=ON ..
make -j8
```

项目运行
``` bash
cp MNN/build/express/libMNN_Express.so /path/to/libs
cp MNN/build/libMNN.so /path/to/libs
cp MNN/build/tools/cv/libMNNOpenCV.so /path/to/libs
cp MNN/include /path/to/include
cp MNN/tools/cv/include /path/to/include

mkdir build && cd build
cmake ..
make -j4
./yolov8_demo yolov8n.mnn test.jpg
```

## Compile MNN library
### Linx/Mac
```bash
git clone https://github.com/alibaba/MNN.git
cd MNN
# copy header file
cp -r include /path/to/MNNExample/mobilenet/cpp
cp -r tools/cv/include /path/to/MNNExample/yolov8/cpp
mkdir build
cmake -DMNN_BUILD_OPENCV=ON -DMNN_IMGCODECS=ON ..
make -j8
cp libMNN.so express/libMNN_Express.so tools/cv/libMNNOpenCV.so /path/to/MNNExample/yolov8/cpp/libs
```

### Windows
```bash
# Visual Studio xxxx Developer Command Prompt
powershell
git clone https://github.com/alibaba/MNN.git
cd MNN
# copy header file
cp -r include /path/to/MNNExample/mobilenet/cpp
cp -r tools/cv/include /path/to/MNNExample/yolov8/cpp
mkdir build
cmake -G "Ninja" -DMNN_BUILD_OPENCV=ON -DMNN_IMGCODECS=ON ..
ninja
cp MNN.dll MNN.lib /path/to/MNNExample/yolov8/cpp/build
```

## Build and Run

#### Linux/Mac
```bash
mkdir build && cd build
cmake ..
make -j4
./yolov8_demo yolov8n.mnn test.jpg
```
#### Windows
```bash
# Visual Studio xxxx Developer Command Prompt
powershell
mkdir build && cd build
cmake -G "Ninja" ..
ninja
./yolov8_demo yolov8n.mnn ../../resource/test.jpg
```