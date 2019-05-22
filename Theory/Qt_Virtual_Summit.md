> This document gathers information collected during the **Qt Virtual Summit** which took place on the 12-13-14 February 2019.

## 1. State of Art

- Qt for Python launched before Xmas 2018.
- Qt for WebAssembly launched in autumn 2018.
- New workflow between designers and developers enabled by Qt Design Studio (2D with Photoshop export) and Qt 3D Studio.
- Clang is now integrated into Qt Creator.
- Unicode support: Localization
- Update in support for JS (ECMA Script 7), Table View, Input handlers.
- Improvements in pre-compiled QML memory usage.
- Qt Safe Renderer for certification.
- Incoming for 2019:
    - Bring Qt to MicroControllers (Cortex M7)
    - Qt 6: Integration to Standard C++
    - Cross platform graphics: OpenGL, Vulkans, DirectX, Metal (2020)
    - Unify 2D and 3D architecture, AR/VR

## 2. Qt for WebAssembly

Purpose:
- build once and deploy everywhere with no install.
- sandbox for security.  

Introduction:
- WebAssembly is a webstandard for binary support.
- Emscripten: toolchain with LLVM (C++) compiler
- Need to compile Qt from sources using:
    ./configure -xplatform wasm-enscription -nomake examples
- Qt Multimedia, Threads and Qt WebEngine not supported yet.
- Running qmake && make produces .wasm, .js and .html files which can be hosted by any classic server.
- Interest in compressing wasm binaries using gzip or compressor.
- Networking support:
    - HTTP (QNetworkAccessManager): Same origin / CORS host
    - WebSocket (QWebSocket): any host
    - WebSocket (QAbstractSocket): Websockify

## 3. Qt for MicroController

- Qt Lite producees smaller binaries.
- targets are: iMX6-7-8, Yocto, RTEMs
- Boot 2 Qt

## 4. Qt in Automation: Smart Building / Farming / Grids

- Protocols:
    - Qt OPC UA
    - Qt KNX IP client implementation
    - Flexible communicatio: MQTT and CoAP
- also using QtWebGL and Qt WebAssembly

## 5. Qt for Python

Why Python:
- according to StackOverflow: 7th most popular, 3rd most loved, 1st most wanted.
- Tiobe Index
- Linux Journal

Pros of Python:
- Dynamically typed
- Fast prototyping
- No memory management

Shiboken2 with Clang make the mix between the two languages.  
Coding Style is impacted using both underscore_names (Py) and camelCaseNames (Qt).  
Install using: `$ pip install PySide2`

## 6. Qt Widget
https://www.youtube.com/watch?v=Rav8AIXt_40

## 7. Qt Internationalization & Localization

Prepare applications for translation: APIs
- `tr()` in c++, qsTr() in qml
- `tr()` is a macro defined in QObject -> it has the notion of the context.
- the context is usually the class where it is called (or qml file).
- also a disambiguation argument.
- and an integer context for plural management.
It should be used:
```cpp
MyClass::tr("hello");
QCoreApplication::translate("MyClass", "hello");

tr("My name is %1").arg(firstName);

tr("Found %ln item(s", nullptr, n); // %ln refers to localized ...

static const char *str = QT_TRANSLATE_NOOP("MyClass", "hello");
tr(str);
```

**lupdate** scans all the sources files for string and context with Qt Linguist and
produces a myapp_de.ts.  
**lconvert** make this file in a comprehensive format for translation.  
**lrelease** produce myapp_de.qm for the application.  

in the .pro file:
```
TRANSLATIONS = i18n/myapp_de.ts \
                i18n/myapp_en.ts

OTHER_FILES = $$TRANSLATIONS
```
Tools -> Linguist -> lupdate  
on the file click right and open with Qt Linguist.

Install the translation in main.cpp.  
```cpp
QTranslator qtTranslator, appTranslator;
if (qtTranslator.load(QLocal(), QLatin1String(...)
    app.install(qtTranslator);
```

QQmlApplicationEngine automatically loads files with a specific format from i18n
repertory.  
C++ use `QT_RESTRICTED_CAST_FROM_ASCII`  
Set the language from the settings, not the environment.  
lupdate interprets specific comments starting with `//:` my context for helping translators.  

**Qlocale** for formatting, managing the currency, time and data size.  
See `QString::localAwareCompare()` and `QCollator`.

In QML use setNewDefaultLocal to update the language on the fly but this is a bit of work and it is recommanded to relaunch the application.  

## 8. Designers and Qt Developers

See Photoshop Bridge for PSD exportation.
