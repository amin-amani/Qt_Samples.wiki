in the main function simply add these lines on include part
````
#include <QtQuick/qquickview.h>
#include <QGuiApplication>
#include <QtQml/QQmlEngine>
#include <QtQml/QQmlContext>
```
use the below code inside the main function to setup the root object
```
QQuickView view;
    view.engine()->rootContext()->setContextProperty("ui", &ui);
    view.engine()->rootContext()->setContextProperty("liveImageProvider",liveImageProvider);
     view.engine()->addImageProvider("live",liveImageProvider);
    view.setSource(QUrl(QLatin1String("qrc:/UI/qml/main.qml")));
    ui.RootObject=view.rootObject();
    ui.View=&view;

```
create UI class
```
void UI::Init(CameraDevice*camera)
{

    View->showMaximized();

}
```
call function in the root object
```
    QMetaObject::invokeMethod((QObject*)RootObject, "updateCameraList",
                                Q_ARG(QVariant,QVariant::fromValue(values))

                              );
```
call function in the child of the root:
attention: you have to set objectName property inside qml object to access as child
```
  ColorTrimBox
    {
        id:redTrim
     objectName: "redTrim"
        colorName: "Red"
        targetHue: 357
        targetSat: 69.1
    }
```

```
QObject* temp=(QObject*)RootObject;
    QMetaObject::invokeMethod(temp->findChild<QObject *>("redTrim"), "test",
                                Q_ARG(QVariant,QVariant::fromValue(1))

                              );
```

