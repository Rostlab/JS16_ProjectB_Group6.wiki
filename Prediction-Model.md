## Overview:
A total of 31 features which includes age, gender, popularity, character relation to dead, nobility, house etc., was collected for 1946 characters. The Final prediction model uses 26 attributes.

Please see [here](https://github.com/Rostlab/JS16_ProjectB_Group6/wiki/Feature-Selection) for the list of features and their description.

## Datasets:
Below 3 datasets were used to come up with the prediction model
1. Dataset 1(115 instances) - Only popular characters 
1. Dataset 2(971 instances)  - Characters who are either popular or have a title 
1. Dataset 3(1946 instances) - Full dataset

## Peformance
With the default options, the Support Vector classifier(SMO) with polykernel gave a good result for Dataset 1.

**Dataset 1**. Popular Characters (normalized popularity score > 0.34)  
No of instances = 115  
=== Detailed Accuracy By Class ===  

            TP Rate   FP Rate   Precision   Recall  F-Measure   ROC Area  Class
              0.691     0.267      0.704     0.691     0.697      0.788    Alive
              0.733     0.309      0.721     0.733     0.727      0.792    Dead
Weighted Avg. 0.713     0.289      0.713     0.713     0.713       0.79    

=== Confusion Matrix ===  

> a   b <-- classified as  
> 38 17 | a = Alive  
> 16 44 | b = Dead  
  
However the performance for dataset 2 and dataset 3 were not the same. This could be attributed to the large number of missing features for many of the characters in these larger datasets. 

Dataset 2 and dataset 3 was tested with other Classification algorithms(Naive Bayes, Random Tree, RBFNetwork). However the Support vector classifier provided better results than other classification algorithms.

## Final Prediction Model
A better result was obtained when using SMO polykernel along with [ThresholdSelector](https://rapid-i.com/wiki/index.php?title=Weka:W-ThresholdSelector). Additionally the data was preprocessed by removing missing values with mean or median. This result has been used to determine the PLOD for the characters.

Here is the result summary of the final prediction model  

=== **Summary** ===  
Total Number of Instances 1946  
Number of Attributes Used 26  

Correctly Classified Instances 1433 73.6382 %  
Incorrectly Classified Instances 513 26.3618 %  
Kappa statistic 0.3544  
Mean absolute error 0.32  
Root mean squared error 0.4307  
Relative absolute error 84.3261 %  
Root relative squared error 98.902 %  

=== **Detailed Accuracy By Class** ===

             TP Rate   FP Rate   Precision   Recall  F-Measure   ROC Area  Class
              0.784     0.402      0.851     0.784     0.816      0.76     Alive  
              0.598     0.216      0.485     0.598     0.536      0.76     Dead  
Weighted Avg. 0.736     0.355      0.758     0.736     0.745      0.76    


=== Confusion Matrix ===  

>   a    b <-- classified as  
> 1137 314 | a = Alive  
>  199 296 | b = Dead  

**Ranking of Attributes using Relief F score**  
> 0.09480986639259702      FfC  
> 0.07291363981192191      house  
> 0.05979625565956465      culture  
> 0.052158273381294196     DwD  
> 0.043165467625899026     isNoble  
> 0.043165467625899026     male  
> 0.03491544426796254      title  
> 0.028145764263670943     age  
> 0.027749229188078366     SoS  
> 0.024768756423432896     isMarried  
> 0.01783144912641327      isAliveSpouse  
> 0.01505652620760542      CoK  
> 0.013514902363823281     isRelatedToDead  
> 0.01228160328879757      GoT  
> 0.010739655549845857     popularityScore  
> 0.004367934224049325     isAliveFather  
> 0.0038540596094552874    isPopular  
> 0.0036485097636176724    isAliveMother  
> 0.0034943473792394615    isAliveHeir  
> 0.0030524152106885974    numDeadRelations  
> 0.0010731507869434253    spouse  
> 0.0001523361764684993536 father  
> 0.0001518796244910712576 mother  
> 0.00010044143503417536   heir  

## PLOD 
Below are the top 10 PLODs  

Top 10:  
> Grazdan zo Galare 99.6  
> Ghael 99.3  
> Tytos Blackwood 99.3  
> Tyrion Tanner 98.4  
> Valaena Velaryon 98.3  
> Lancel Lannister 98.2   
> Zollo 98  
> Tommen Baratheon 97.9  
> Urswyck 97.9  
> Willis Fell 97.8  

The PLOD for all characters are here -> [weka_pred.json.txt](https://github.com/Rostlab/JS16_ProjectB_Group6/files/190822/weka_pred.json.txt)