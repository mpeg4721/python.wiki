假设一张图片存在一个list中，由于list能够嵌套，所以其对于图像的操作一般不是很方便，我们需要将其转换成一个一维数组，再转换成一个二维数组，并通过image类将其显示出来。
import numpy 
from PIL import Image
from pylab import *



imagearray = numpy.array(training_data[0][0]);
此时imagearray中保存了一维图像的灰度图，通过
imagearray.shape可以查看这个数组的维数

imagearray = imagearray.reshape(28,28)

将一维图像数据换成二维数组

通过命令

imshow(imagearray)

gray()  #设置灰度图

show()

就可以把数据显示出来

