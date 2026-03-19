add_definitions(-DTRANSLATION_DOMAIN=\"plasma_applet_org.kde.plasma.roundedpager\")
plasma_add_applet(org.kde.plasma.roundedpager
    QML_SOURCES
        qml/main.qml
        qml/config.qml
        qml/configGeneral.qml
    CPP_SOURCES
        pagermodel.cpp
        windowmodel.cpp
    RESOURCES
        main.xml
    GENERATE_APPLET_CLASS
)

target_link_libraries(org.kde.plasma.roundedpager PRIVATE
    KF6::ConfigCore
    KF6::WindowSystem
    Plasma::Plasma
    Plasma::Activities
    PW::LibTaskManager
    Qt::Core
    Qt::DBus
    Qt::Qml
    Qt::Quick
)
