# <code>IJsUiActions</code>

Interface to communicate with the c# backend.
```csharp
public interface Exomia.CEF.Interaction.IJsUiActions

```

## Methods

<details><summary><code>void</code> Trigger(<code>Int32</code> key, <code>Object[]</code> args)</summary><h3>Summary:</h3><p>[vue-ui] call this function to trigger actions bound to the key value.</p><h3>Parameter:</h3><p><ul><li><code>key</code> - The key.</li><li><code>args</code> - A variable-length parameters list containing arguments.</li></ul></p><hr /></details>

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
    : IUiInputWrapper, IInputHandler, IRawInputHandler

```

## Constructors

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>.ctor</code> UiInputWrapper()<br /></dl>

___
## Properties

<details><summary><code>IInputHandler</code> InputHandler</summary><h3>Summary:</h3><p>The input handler.</p><hr /></details>

___
## Methods

<details><summary><code>void</code> RemoveFlag(<code>Int32</code> flag)</summary><h3>Summary:</h3><p>[vue-ui] call this function to enable input forwarding, for a specific flag, to the <a href="Exomia.CEF.Interaction.UiInputWrapper#inputhandler">Exomia.CEF.Interaction.UiInputWrapper.InputHandler</a>.</p><h3>Parameter:</h3><p><ul><li><code>flag</code> - the flag to remove</li></ul></p><h3>Remarks:</h3><p><br />                flags:<br />                    KEY_DOWN = 1,<br />                    KEY_UP = 2,<br />                    KEY_PRESS = 4,<br />                    KEY_EVENT = 8,<br />                    KEY_ALL = 15,<br />                    MOUSE_DOWN = 16,<br />                    MOUSE_UP = 32,<br />                    MOUSE_CLICK = 64,<br />                    MOUSE_MOVE = 128,<br />                    MOUSE_WHEEL = 256,<br />                    MOUSE_ALL = 496,<br />                    ALL = 511<br /></p>
<hr /></details>
<details><summary><code>void</code> SetFlag(<code>Int32</code> flag)</summary><h3>Summary:</h3><p>[vue-ui] call this function to disable input forwarding, for a specific flag, to the <a href="Exomia.CEF.Interaction.UiInputWrapper#inputhandler">Exomia.CEF.Interaction.UiInputWrapper.InputHandler</a>.</p><h3>Parameter:</h3><p><ul><li><code>flag</code> - the flag to set</li></ul></p><h3>Remarks:</h3><p><br />                flags:<br />                    KEY_DOWN = 1,<br />                    KEY_UP = 2,<br />                    KEY_PRESS = 4,<br />                    KEY_EVENT = 8,<br />                    KEY_ALL = 15,<br />                    MOUSE_DOWN = 16,<br />                    MOUSE_UP = 32,<br />                    MOUSE_CLICK = 64,<br />                    MOUSE_MOVE = 128,<br />                    MOUSE_WHEEL = 256,<br />                    MOUSE_ALL = 496,<br />                    ALL = 511<br /></p>
<hr /></details>

___
