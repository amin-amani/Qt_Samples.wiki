### install cqtdeployer

```
sudo snap install cqtdeployer
```

### go to build path and use these commands to create binary
```
cqtdeployer -bin /path-to-binary -qmake /qmake-path  -libDir lib/ /otherlib-path -recursiveDepth 5
cqtdeployer -bin ImageVideoClassifier/ImageClassifier -qmake /home/amin/Qt5.14.1/5.14.1/gcc_64/bin/qmake  -libDir lib/ -recursiveDepth 5
```
this command create folder Named DistributionKit folder use this to create installer or standalone application


ref:

https://muhammetkucuk.com/qt-deployment-with-cmake-for-automation/

https://evileg.com/en/post/600/

https://stackoverflow.com/questions/62492262/create-executable-from-linux-using-qt-5-c-and-opencv