<h2>Events</h2>

<p>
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
<br />
</p>

<h2>Handles</h2>

<p>
Handles are intelligent pointers to reference-counted objects.<br />

> [!NOTE]
> Your objects are deleted automatically when no longer needed.

```cpp
auto str=String::Create("%i items", count); // Handle<String>
Console::Print(str);
return; // Delete string
```
</p>
