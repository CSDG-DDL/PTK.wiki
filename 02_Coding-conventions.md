- No abbreviation in the naming:  
```C#
Element someElem; // no good
```
```C#
Element someElement; // OK
```

- Use plural forms to indicate “List” type:  
```C#
double numbers; // no good
```  
```C#
List<double> Numbers; // OK
```

- Use suffix “-Map” to indicate “Dictionary” type:  
```C#
Dictionary<int, string> someMap;  // OK
```

- No “field parameters” in a Class. Use “properties” with pascal-case instead:

```C# 
int some_number; // No good
```

```C# 
public int SomeNumber {get; private set; } // OK
```

- Use "field parameters" with camel-case only when you have to insert conditions in the Set or Get (mainly in private)

```C# 
// OK example
class SomeClass 
{
  private double someHeight;
  public double GetHeight()
  {
    return someHeight;
  }
  public bool SetHeight(double _height)
  {
    if (_height>=0)
    {
      someHeight = _height;
      return true;
    }
    return false;
  }
}
```
- Use parameters only in methods:  
```C#
class SomeClass  
{  
  int x; // No good to have a parameter here.
  public SomeFunction()  
  {  
    int x; // OK to have one here.
  }  
}  
```

- Use Pascal-case for methods
```C#
public void some_function(){...} // No good
```
```C#
public void SomeFunction(){...} // OK
```
- Use camel-case for the arguments in a method, and put the prefix "_".
```C#
public void SomeFuntion(int _x){...} // OK
```
- Do not repeat class name as a prefix for the property names.
```C#
class Structure
{
  string StructureSomeProperty {get; private set; } // no good
  string SomeProperty {get; private set; } // OK
}
```
- Use "string" class instead of "String class"
```C#
String someString; // no good
```
```C#
string someString; // good
```
- instead of using huge values, please consider to use followings:  

```C#
int.MaxValue
int.MinValue
double.MaxValue
double.Minvalue
```