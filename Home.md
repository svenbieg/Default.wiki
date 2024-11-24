## Handles

Handles are intelligent pointers to reference-counted objects.<br />
When the last handle is released, the object is deleted automatically.
> [!WARNING]
> ISO C++ does not yet recognize handles.

```cpp
auto str=new String("abc"); // Possible memory-leak
Handle<String> str=new String("abc"); // Workaround
```

<br />
Variable-sized objects with handles should be possible in the future.

```cpp
class Object
{
public:
    template <class _obj_t> inline Handle<_obj_t> operator new(std::size_t Size) { return (_obj_t*)::operator new(Size); }
};

class String: public Object
{
public:
    String(LPCSTR Value);
    std::size_t String::operator new(LPCSTR Value);

private:
    UINT m_Length;
    CHAR m_Buffer[];
};

String::String(LPCSTR value):
m_Length(sizeof(this)-sizeof(String)-1)
{
StringCopy(m_Buffer, m_Length+1, value);
}

std::size_t String::operator new(LPCSTR value)
{
UINT len=StringLength(value);
return sizeof(String)+len+1;
}
```

<br />

## Events

The first argument of an event is the owner, followed by optional additional arguments.

```cpp
class Bool: public Object
{
public:
    Event<Bool, BOOL> Changed;
}
```

<br />
Event-handlers can be static or member-functions.

```cpp
VOID OnValueChanged();
VOID OnValueChanged(BOOL Value);
VOID OnValueChanged(Bool* Sender, BOOL Value);
VOID Example::OnValueChanged();
VOID Example::OnValueChanged(BOOL Value);
VOID Example::OnValueChanged(Bool* Sender, BOOL Value);
```

<br />
You can add event-handlers to an event like this:

```cpp
Handle<Bool> value=new Bool();
value->Changed.Add(OnValueChanged); // Static
value->Changed.Add(this, &Example::OnValueChanged); // Member-function
```

<br />

> [!IMPORTANT]
> If Your event-handler is a member-function, You have to remove it manually in the destructor.

```cpp
Example::~Example()
{
g_Value->Changed.Remove(this);
}
```
