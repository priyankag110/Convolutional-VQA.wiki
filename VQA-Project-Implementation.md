# Convolutional-VQA

We are refering to following Github Link for our VQA project: 


https://github.com/paarthneekhara/convolutional-vqa  


## Dataset Used:
We are using MSCOCO Dataset for our project and You can download the dataset at following link:

https://visualqa.org/download.html

We are going to download following 3 dataset:

![](https://github.com/priyankag110/Convolutional-VQA/blob/master/Images/Datset.PNG)


Keyword Specifics:

Download Images based on your keywords and split images into Training and Testing/Validation Images ( Split could be 80/20 or 70/30)


## Data Preprocessing:

If you check the format of Questions and corresponding annotations file we need to download annotations/questions based only on our image ids:

### Preprocessing of Questions File:

Refer the code at: Data_Preprocess/questions.py

You have to pass image ids(Based on your keyword) and MSCOCO questions 2017 file(Downloaded previously) as input.

Output of the program will be annotations file based on image id provided in input.(Initial part of output file you need to copy from MSCOCO questions file( Info part from MSCOCO questions file)

### Preprocessing of Annotations File:

Refer the code at: Data_Preprocess/annotations.py

You have to pass image ids(Based on your keyword) and MSCOCO annotations 2017 file(Downloaded previously) as input.

Output of the program will be annotations file based on image id provided in input.(Initial part of output file you need to copy from MSCOCO annotations file( Info part from MSCOCO annotations file)


Both the above programs can be run for Validation Image Ids as well.









