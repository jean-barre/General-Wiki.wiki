This document intends to gather coding guidelines for a Qt application.  
[This](https://doc.qt.io/qt-5/qtquick-bestpractices.html) page refers best practices in Qt Quick applications.

### Qt Quick - QML and C++ interactions
I wish to focus on the global design of the Qt Quick application, the interactions between C++ and QML.  
In order to prevent C++ logic layer dependency on the QML presentation layer, it is recommended to expose the C++ class to the QML runtime.  
[This](https://doc.qt.io/qt-5/qtqml-cppintegration-topic.html) page showcase a way to do it.  
[This](https://doc.qt.io/qt-5/qtqml-cppintegration-exposecppattributes.html) page gives a deeper view on how to expose C++ attributes, whether it is a classic type, a Qt class, a list, a custom class or a group of properties.  

Their are several ways to expose a C++ class. To quickly determine which integration method is appropriate for the situation, the following flowchart can be used:

![alt text](https://doc.qt.io/qt-5/images/cpp-qml-integration-flowchart.png)

### Qt Language Bindings
[This](https://wiki.qt.io/Language_Bindings) page refers all the possible bindings with the Qt framework.

### Qt and C++ Standards
Adopt new usage of the Qt library taking advantage of [C++11](https://woboq.com/blog/cpp11-in-qt5.html) and [C++14](https://woboq.com/blog/cpp14-in-qt.html).