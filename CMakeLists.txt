cmake_minimum_required(VERSION 3.16)
project(demo1 VERSION 0.1 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTORCC ON)
set(CMAKE_AUTOUIC ON)

find_package(Qt6 REQUIRED COMPONENTS Gui Qml Quick Core)

qt_add_executable(appdemo1
    main.cpp
    image.h
    image.cpp
)

qt_add_qml_module(appdemo1
    URI appdemo1
    VERSION 1.0
    RESOURCE_PREFIX "/"
    QML_FILES Main.qml
)

if(ANDROID)
    set_property(TARGET appdemo1 PROPERTY QT_ANDROID_PACKAGE_SOURCE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/android")
endif()

target_link_libraries(appdemo1 PRIVATE Qt6::Gui Qt6::Core Qt6::Qml Qt6::Quick)
