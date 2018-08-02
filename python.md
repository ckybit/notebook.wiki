###  1:读txt文件
'''
with open('xx.txt', 'r') as f:
    lines = f.readlines()
    for line in lines:
'''

# 2:解析json
'''
import json
with open('xx.json', 'r') as f:
    txt = f.readlines()
strJson = "".join([ txt.strip().rsplit("}", 1)[0], "}"])
text = json.loads(strJson)
'''

# 3:遍历某个目录下的所有文件/文件夹
'''
import os
g = os.walk('images')
for path, dir_list, file_list in g:
    for dir_name in dir_list:
        single_dir = os.path.join(path, dir_name)
    for single_file in file_list:
        #.....
'''

# 4:判断是否存在某个文件、文件夹
'''
os.path.isfile('/mnt/x.txt')
os.paht.isdir('/mnt/)
'''

# 5: opencv画矩形框
'''
# opencv 的 rect: (x, y, w, h)
import cv2
image = cv2.imread('images/1.jpg')
cv2.rectangle(image, (x1, y1), (x2, y2), (0, 255, 0), 4)  #左上、右下
cv2.imwrite('images/2.jpg', image)
'''

# 6: 划分验证集和训练集
'''
from sklearn import cross_validation
train, val = cross_validation.train_test_split(total_list, test_size=0.05)
'''
