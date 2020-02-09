# <code>IJsUiActions</code>

<br />                Interface to communicate with the c# backend.<br />
```csharp
public interface Exomia.CEF.Interaction.IJsUiActions

```

## Methods

<details><summary><code>void</code> Trigger(<code>Int32</code> key, <code>Object[]</code> args)</summary><h3>Summary:</h3><p><br />                [vue-ui] call this function to trigger actions bound to the key value.<br /></p><h3>Parameter:</h3><p><ul><li><code>key</code> - The key.</li><li><code>args</code> - A variable-length parameters list containing arguments.</li></ul></p><hr /></details>

___
# <code>IUiActionHandler</code>

<br />                Interface for user interface action handling.<br />
```csharp
public interface Exomia.CEF.Interaction.IUiActionHandler

```

## Events

<details><summary><code>TriggerHandler</code> Trigger</summary><h3>Summary:</h3><p><br />                Occurs when a trigger is invoked from javascript code.<br /></p><hr /></details>

___
# <code>UiActions</code>

<br />                An ui action class. This class cannot be inherited.<br />
```csharp
public class Exomia.CEF.Interaction.UiActions
    : IJsUiActions, IUiActionHandler, IDisposable

```

## Constructors

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>.ctor</code> UiActions()<br /></dl>

___
## Methods

<details><summary><code>void</code> Dispose()</summary><h3>Summary:</h3><p><br />                Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged/managed resources.<br /></p><hr /></details>
<details><summary><code>void</code> Trigger(<code>Int32</code> key, <code>Object[]</code> args)</summary><h3>Summary:</h3><p><br />                [vue-ui] call this function to trigger actions bound to the key value.<br /></p><h3>Parameter:</h3><p><ul><li><code>key</code> - The key.</li><li><code>args</code> - A variable-length parameters list containing arguments.</li></ul></p><hr /></details>

___
# <code>UiInputWrapper</code>

<br />                An input wrapper. This class cannot be inherited.<br />
```csharp
public class Exomia.CEF.Interaction.UiInputWrapper
    : IUiInputWrapper, IInputHandler, IRawInputHandler

```

## Constructors

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>.ctor</code> UiInputWrapper()<br /></dl>

___
## Properties

<details><summary><code>IInputHandler</code> InputHandler</summary><h3>Summary:</h3><p><br />                The input handler.<br /></p><hr /></details>

___
## Methods

<details><summary><code>void</code> RemoveFlag(<code>Int32</code> flag)</summary><h3>Summary:</h3><p><br />                [vue-ui] call this function to enable input forwarding, for a specific flag, to the <a href="Exomia.CEF.Interaction.UiInputWrapper#inputhandler">Exomia.CEF.Interaction.UiInputWrapper.InputHandler</a>.<br /></p><h3>Parameter:</h3><p><ul><li><code>flag</code> - the flag to remove</li></ul></p><h3>Remarks:</h3><p><br />            &nbsp;&nbsp;&nbsp;&nbsp;flags:<br />            &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KEY_DOWN = 1,<br />            &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KEY_UP = 2,<br />            &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KEY_PRESS = 4,<br />            &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KEY_EVENT = 8,<br />            &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KEY_ALL = 15,<br />            &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MOUSE_DOWN = 16,<br />            &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MOUSE_UP = 32,<br />            &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MOUSE_CLICK = 64,<br />            &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MOUSE_MOVE = 128,<br />            &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MOUSE_WHEEL = 256,<br />            &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MOUSE_ALL = 496,<br />            &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ALL = 511<br /></p>
<hr /></details>
<details><summary><code>void</code> SetFlag(<code>Int32</code> flag)</summary><h3>Summary:</h3><p><br />                [vue-ui] call this function to disable input forwarding, for a specific flag, to the <a href="Exomia.CEF.Interaction.UiInputWrapper#inputhandler">Exomia.CEF.Interaction.UiInputWrapper.InputHandler</a>.<br /></p><h3>Parameter:</h3><p><ul><li><code>flag</code> - the flag to set</li></ul></p><h3>Remarks:</h3><p><br />            &nbsp;&nbsp;&nbsp;&nbsp;flags:<br />            &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KEY_DOWN = 1,<br />            &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KEY_UP = 2,<br />            &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KEY_PRESS = 4,<br />            &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KEY_EVENT = 8,<br />            &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KEY_ALL = 15,<br />            &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MOUSE_DOWN = 16,<br />            &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MOUSE_UP = 32,<br />            &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MOUSE_CLICK = 64,<br />            &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MOUSE_MOVE = 128,<br />            &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MOUSE_WHEEL = 256,<br />            &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MOUSE_ALL = 496,<br />            &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ALL = 511<br /></p>
<hr /></details>

___
