# Coding Style

This page is under construction. Check [here](https://github.com/fiffty-50/openpilotlog/discussions/20) for the discussion.

See https://wiki.qt.io/Qt_Coding_Style for general code style guidelines.

|item|convention|example|
|----|----------|-------|
|Directory|All lowercase with `-` for word separator if necessary.|`src/subdirectory/directory-of-doom/`|
|File|All lowercase, follow Qts conventions.|`src/subdirectory/directory-of-doom/adatabase.h`|
|Class|PascalCase, follow Qt convention but change `Q` to `A`| `class ADataBase`|
|Methods|camelCase|`methodOfClass`
|Free Function|camelCase with an extra `a`|`aConquerTheWorld()`|
|Static Function|Without `a` and snake_case to emphasise limited scope|`void utility_function_one()`|
|Important variable|camelCase|`importantVariable`
|Limited scope variables|snake_case|`temporary_variable`|
|constants|All capital snake_case | `const auto IMPORTANT_CONSTANT = ASecretOfUniverse(42);`|
|Type Alias|follow Qt Convention|`using NewType = QMap<QString, int>`|
|Slots|For slots connected to qt signals, use the Qt Convention|`void on_<object name>_<signal name>(<signal parameters>);`|
|Slots|For slots connected to custom signals, use the Qt Convention, but omit the first underscore|`void on<object name>_<signal name>(<signal parameters>);`|
|connecting signals and slots|Use the new QObject::connect syntax (to be ready for Qt6)|example [here](https://wiki.qt.io/New_Signal_Slot_Syntax)|


## Examples

```c++
const auto IMPORTANT_CONSTANT = ASecretOfUniverse(42);

APilotEntry(int throwaway_variable)
    : importantMemberVariable(throwaway_variable)
{}
```
```cpp
- AFooBar           - an important custom class.
- FooBar            - alias of important type.
- aFooBar()         - an important free function
- foo_bar()         - a static "utility" function
- niceVariable      - an important variable
- nice_variable     - a "consumable", limited scope variable.
```
```c++
class Foo {
    int rowId;
    Foo(int row_id) : rowId(row_id) {}
    void set(int parameter);
}

void Foo::set(int parameter)
{
   auto calc_flag = false;
   // complex calculations
   if(!calc_flag)
       return;
   ...
}
```

```cpp
class CustomClass : public QObject
{
    Q_OBJECT
public:
    explicit CustomClass(QObject *parent = nullptr);
    void doStuff();

signals:
    void customSignal(const QString&);
    void otherCustomSignal();
    
private slots:
    // slots connected to qt signals
    void on_QObject_QSignal();
    void on_lineEdit_editingFinished();
    void on_pushButton_clicked();
    // slots connected to custom signals
    void onCustomObject_customSignal(const QString &arg1);
    void onSomeOtherCustomObject_otherCustomSignal();
};
```

```cpp
QObject::connect(sender, &QLineEdit::editingFinished,
                 receiver, &SomeDialog::on_receiver_editingFinished);

QObject::connect(customObject, &CustomClass::customSignal,
                 receiver, &SomeDialog::onReceiver_customSignal);
```