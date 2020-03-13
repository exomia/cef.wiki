# <code>IJsUiActions</code>

Interface to communicate with the c# backend.
```csharp
public interface Exomia.CEF.Interaction.IJsUiActions

```

## Methods

<details><summary><code>void</code> Trigger(<code>Int32</code> key, <code>Object[]</code> args)</summary><h3>Summary:</h3><p>[vue-ui] call this function to trigger actions bound to the key value.</p><h3>Parameter:</h3><p><ul><li><code>key</code> - The key.</li><li><code>args</code> - A variable-length parameters list containing arguments.</li></ul></p><hr /></details>

___
# <code>IJsUiStore</code>

Interface for js user interface store.
```csharp
public interface Exomia.CEF.Interaction.IJsUiStore

```

## Methods

<details><summary><code>IDictionary<String, Object></code> GetState(<code>String</code> moduleName)</summary><h3>Summary:</h3><p>[vue-ui] call this function to retrieve a state of the given module by name.</p><h3>Parameter:</h3><p><ul><li><code>moduleName</code> - The module name to get the state from</li></ul></p><hr /></details>

___
# <code>IUiActionHandler</code>

Interface for user interface action handling.
```csharp
public interface Exomia.CEF.Interaction.IUiActionHandler

```

## Events

<details><summary><code>TriggerHandler</code> Trigger</summary><h3>Summary:</h3><p>Occurs when a trigger is invoked from javascript code.</p><hr /></details>

___
# <code>UiActions</code>

An ui action class. This class cannot be inherited.
```csharp
public class Exomia.CEF.Interaction.UiActions
    : IJsUiActions, IUiActionHandler, IDisposable

```

## Constructors

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>.ctor</code> UiActions()<br /></dl>

___
## Methods

<details><summary><code>void</code> Dispose()</summary><h3>Summary:</h3><p>Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged/managed resources.</p><hr /></details>
<details><summary><code>void</code> Trigger(<code>Int32</code> key, <code>Object[]</code> args)</summary><h3>Summary:</h3><p>[vue-ui] call this function to trigger actions bound to the key value.</p><h3>Parameter:</h3><p><ul><li><code>key</code> - The key.</li><li><code>args</code> - A variable-length parameters list containing arguments.</li></ul></p><hr /></details>

___
# <code>UiInputWrapper</code>

An input wrapper. This class cannot be inherited.
```csharp
public class Exomia.CEF.Interaction.UiInputWrapper
    : IUiInputWrapper, IInputHandler

```

## Constructors

<details><summary><code>.ctor</code> UiInputWrapper(<code>IBrowserHost</code> host)</summary><h3>Summary:</h3><p>Initializes a new instance of the  class.</p><h3>Parameter:</h3><p><ul><li><code>host</code> - The host.</li></ul></p><hr /></details>

___
## Methods

<details><summary><code>void</code> RegisterInput(<code>IInputDevice</code> device)</summary><h3>Summary:</h3><p>Registers the input described by device.</p><h3>Parameter:</h3><p><ul><li><code>device</code> - The device.</li></ul></p><hr /></details>
<details><summary><code>void</code> RemoveFlag(<code>Int32</code> flag)</summary><h3>Summary:</h3><p>[vue-ui] call this function to enable input forwarding, for a specific flag.</p><h3>Parameter:</h3><p><ul><li><code>flag</code> - the flag to remove.</li></ul></p><h3>Remarks:</h3><p>&nbsp;&nbsp;&nbsp;&nbsp;flags:<br />                <br />                &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KEY_DOWN = 1,<br />                <br />                &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KEY_UP = 2,<br />                <br />                &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KEY_PRESS = 4,<br />                <br />                &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KEY_EVENT = 8,<br />                <br />                &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KEY_ALL = 15,<br />                <br />                &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MOUSE_DOWN = 16,<br />                <br />                &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MOUSE_UP = 32,<br />                <br />                &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MOUSE_CLICK = 64,<br />                <br />                &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MOUSE_MOVE = 128,<br />                <br />                &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MOUSE_WHEEL = 256,<br />                <br />                &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MOUSE_ALL = 496,<br />                <br />                &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ALL = 511.</p>
<hr /></details>
<details><summary><code>void</code> SetFlag(<code>Int32</code> flag)</summary><h3>Summary:</h3><p>[vue-ui] call this function to disable input forwarding, for a specific flag.</p><h3>Parameter:</h3><p><ul><li><code>flag</code> - the flag to set.</li></ul></p><h3>Remarks:</h3><p>&nbsp;&nbsp;&nbsp;&nbsp;flags:<br />                <br />                &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KEY_DOWN = 1,<br />                <br />                &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KEY_UP = 2,<br />                <br />                &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KEY_PRESS = 4,<br />                <br />                &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KEY_EVENT = 8,<br />                <br />                &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KEY_ALL = 15,<br />                <br />                &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MOUSE_DOWN = 16,<br />                <br />                &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MOUSE_UP = 32,<br />                <br />                &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MOUSE_CLICK = 64,<br />                <br />                &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MOUSE_MOVE = 128,<br />                <br />                &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MOUSE_WHEEL = 256,<br />                <br />                &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MOUSE_ALL = 496,<br />                <br />                &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ALL = 511.</p>
<hr /></details>
<details><summary><code>void</code> UnregisterInput(<code>IInputDevice</code> device)</summary><h3>Summary:</h3><p>Unregister the input described by device.</p><h3>Parameter:</h3><p><ul><li><code>device</code> - The device.</li></ul></p><hr /></details>

___
