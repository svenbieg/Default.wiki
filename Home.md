<h2>Handles</h2>

Handles are intelligent pointers to reference-counted objects.<br />
When the last handle is released, the object is deleted automatically.
> [!WARNING]
> ISO C++ does not yet recognize handles.

```cpp
auto str=new String("abc"); // Possible memory-leak
Handle<String> str=new String("abc"); // Workaround
```
<br />

<h2>Events</h2>

The first argument of an event is the owner, followed by optional additional arguments.<br />

```cpp
class Bool: public Object
{
public:
    Event<Bool, BOOL> Changed;
}
```

<br />
Event-handlers can be static or member-functions.<br />
<br />

```cpp
VOID OnValueChanged();
VOID OnValueChanged(BOOL Value);
VOID OnValueChanged(Bool* Sender, BOOL Value);
VOID Example::OnValueChanged();
VOID Example::OnValueChanged(BOOL Value);
VOID Example::OnValueChanged(Bool* Sender, BOOL Value);
```

<br />
You can add event-handlers to an event.<br />
<br />

```cpp
Handle<Bool> value=new Bool();
value->Changed.Add(OnValueChanged); // Procedure
value->Changed.Add(this, &Example::OnValueChanged); // Member-procedure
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
