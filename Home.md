This is my standard-library for C++ applications.

## Handles

Handles are intelligent pointers to reference-counted objects.<br />
When there is no more handle, the object is deleted automatically.<br />

```
auto str=new String("abc"); // ISO C++ does not yet recognize handles
Handle<String> str=new String("abc"); // This does the trick
```

<br />
Variable sized objects with handles should be possible in the future.<br />

```
std::size_t String::operator new(LPCSTR value);
Handle<String> String::operator new(std::size_t size);
```

## Events

The first argument of an event is the owner, followed by additional arguments.<br />

```
class Bool: public Object
{
public:
    Event<Bool, BOOL> Changed;
}
```

<br />
Event-handlers can be static or member-functions.<br />

```
VOID OnValueChanged();
VOID OnValueChanged(BOOL Value);
VOID OnValueChanged(Bool* Sender, BOOL Value);
VOID Example::OnValueChanged();
VOID Example::OnValueChanged(BOOL Value);
VOID Example::OnValueChanged(Bool* Sender, BOOL Value);
```

<br />
You can add event-handlers to an event like this:

```
Handle<Bool> value=new Bool();
value->Changed.Add(OnValueChanged); // Static
value->Changed.Add(this, &Example::OnValueChanged); // Member-function
```

<br />
If Your event-handler is a member-function, You have to remove it manually in the destructor.<br />

```
Example::~Example()
{
g_Value->Changed.Remove(this);
}
```
