<h2>Handles</h2>

<p>
Handles are intelligent pointers to reference-counted objects.<br />

> [!NOTE]
> No need to take care.

```cpp
auto str=String::Create("abc"); // Handle<String>
```

You can forward Your handle to lists and maps in different tasks, and You can forget about it.<br />
Your objects are deleted automatically when no longer needed, even when an exception is thrown.<br />
There is no garbage and no garbage-collection.
</p>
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
auto value=Bool::Create();
value->Changed.Add(OnValueChanged); // Procedure
value->Changed.Add(this, &Example::OnValueChanged); // Member-procedure
```

<br />

> [!IMPORTANT]
> If Your event-handler is a member-function, You have to remove it manually in the destructor.

```cpp
Example::~Example()
{
m_SystemTimer->Triggered.Remove(this);
}
```
