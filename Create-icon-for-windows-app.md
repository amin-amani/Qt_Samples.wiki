in orther to create icon for your app copy your .ico file into project directory.
first of all create qt5app.rc file contains these:
```
IDI_ICON1               ICON    "app.ico"
```
with qmake:
```
RC_ICONS = app.ico
```
add this line in cmake 
```
set(APP_ICON_RESOURCE_WINDOWS "${CMAKE_CURRENT_SOURCE_DIR}/qt5app.rc")
```
add  ${APP_ICON_RESOURCE_WINDOWS} in add_executable part like below:
```
add_executable(${PROJECT_NAME} "main.cpp" ${APP_ICON_RESOURCE_WINDOWS}  ${QT_SOURCES} ${QT_RESOURCES_CPP} ${QT_FORMS_HPP} ${QT_MOC_HPP})
```