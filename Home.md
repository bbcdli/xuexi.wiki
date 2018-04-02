the xuexi wiki! lingyige jiao xuexitushu
* https://www.zhihu.com/question/51788678 taolun
* https://www.zhihu.com/question/20210846 zixue
* https://note.youdao.com/share/?id=19256058d87f47346ed761dec80999a3&type=note#/ install qt
* https://github.com/llSourcell/Self-Driving-Car-Demo/blob/master/plotting.py 
* http://www.cvlibs.net/datasets/kitti/eval_odometry.php

https://github.com/jinfagang/keras_frcnn   #further

http://m.blog.csdn.net/aliceyangxi1987/article/details/70789242 #5 fen zhong

car simu
* EaY5QiZwSP4 simulate a self-driving car
* https://github.com/xslittlegrass/CarND-Behavioral-Cloning

lunwen
http://ai2-s2-pdfs.s3.amazonaws.com/ac72/15af97ed57f073dd3bb03188ac313e62e5fb.pdf

https://sagivtech.com/2016/11/10/post-2/ localization hong lv deng


www.verycd.com  pdf scanned books
http://gen.lib.rus.ec/   books for scholar



#use global setting
from PIL import Image
def set_global():
    global test_label_file_a
    global w_resize
    global h_resize
    global crop_x1
    global crop_x2
    global crop_y1
    global crop_y2
    global LABELS
    global LABEL_names
    global LABEL_short
    global Misclassified
    global CorrectClassified
    global maxNumSaveFiles
    global patches
    global data
    global data_label_file
    global data_label_path
    global test_label_path
    global test_images
    global test_label_file
    global test_label_path1
    global absolute_path
    global LABELS_en

########################################################################################################

    h_resize = 184#64#184 #124 has seq error # 28 initialize a value, sometimes it will be changed a bit after performing "imutils.resize()"
    w_resize = 184#64#184  # it is still tricky to find proper initial values

    crop_x1 = 100  # [350:750,610:1300] #hy: [y1:y2,x1:x2]
    crop_x2 = 420
    crop_y1 = 100
    # crop_y2 = (crop_y1 + (crop_x2-crop_x1))*h_resize/w_resize #according to accepted shape by tensorflow
    crop_y2 = crop_y1 + (crop_x2 - crop_x1) * h_resize / w_resize  # according to accepted shape by tensorflow

    # Here notice to add '/' at the end of subdirectory name
    num_of_classes = 6

    if num_of_classes == 6:
        LABELS = ['hinten/', 'links/', 'oben/', 'rechts/', 'unten/', 'vorn/']
        LABELS_en = ['back/', 'left/', 'top/', 'right/', 'bottom/', 'front/']
        LABEL_names = ['hinten', 'links', 'oben', 'rechts','unten', 'vorn']
        LABEL_short = ['H', 'L', 'O', 'R','U', 'V']


    Misclassified = '../classified/Misclassified'
    CorrectClassified = '../classified/CorrectClassified'
    maxNumSaveFiles = 1000

    absolute_path = '../'
    patches = absolute_path + './tmp/input_patches/'
    data = absolute_path + '/Data/top_data/training/'   # './Test_Images/MA_test_6cl/'#top_data/training/' #
    data_label_path = data + '/*/*'
    data_label_file = absolute_path + './FileList.txt'

    test_label_path1 = absolute_path + './Test_Images/testpkg2_no_bg/' + '/*/*'


    test_label_file = absolute_path + './FileList_TEST.txt'

#http://rnd.azoft.com/object-detection-fully-convolutional-neural-networks/