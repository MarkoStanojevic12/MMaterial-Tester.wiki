## Creating `.qmlls.ini` Files for Improved QML Development

### Overview
By generating `.qmlls.ini` files in **MMaterial** (or your respective modules), you can:
- Avoid false warnings
- Enable auto-complete functionality for QML

**Before:**
![image](https://github.com/user-attachments/assets/b95c996a-8b18-48f2-b5c6-dfb216622e1f)

**After:**
![image](https://github.com/user-attachments/assets/3314ad9a-7030-4a4b-a653-2f6988e110f9)

### Steps to Generate `.qmlls.ini`
1. Open your **Projects** in Qt Creator (or your IDE).  
2. Go to **Build** \> **CMake** \> **Current Configuration**.  
3. Select **Add** \> **Boolean**.  
4. Enter `DQT_QML_GENERATE_QMLLS_INI` for the name.  
5. Set its value to **ON**.  
6. Rebuild your project.

Once rebuilt, Qt will automatically create the necessary `.qmlls.ini` files within the build output, improving code analysis and auto-completion features.

---

### References
For more information, see the official Qt documentation:  
[Qt QML Generate .qmlls.ini Variable (Qt 6.7)](https://doc.qt.io/qt-6.7/cmake-variable-qt-qml-generate-qmlls-ini.html)

Official Qt-s setup tutorial:
https://www.qt.io/blog/issues-with-qml-language-server-integration-in-qt-creator-14.0-and-15.0
