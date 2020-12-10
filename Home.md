# Welcome to the openpilotlog wiki!

## Code Style Conventions

* See https://wiki.qt.io/Qt_Coding_Style for general code style guidelines.
* [WIP] Use snake_case for local "single use" variables like temporaries or constructor inputs.  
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
* Classes use the PascalCase naming convention.
* Functions start with a lower case letter and are camelCased.

## Contribute to the project

Get in touch here [here](mailto:felix.turo@gmail.com?subject=[GitHub]%20Contributing%20to%20openPilotLog)

