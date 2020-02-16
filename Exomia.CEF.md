# <code>CefWrapper</code>

A cef wrapper for clean initialization and shutdown.
```csharp
public class Exomia.CEF.CefWrapper
    : IDisposable

```

## Methods

<details><summary><code>void</code> Dispose()</summary><h3>Summary:</h3><p>Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged/managed resources.</p><hr /></details>

___
## Static Methods

<details><summary><code>IDisposable</code> Create(<code>Action<Dictionary<String, String>></code> overrideCommandLineSettings = null)</summary><h3>Summary:</h3><p>Creates a new .</p><h3>Parameter:</h3><p><ul><li><code>overrideCommandLineSettings</code> - Override settings.</li></ul></p><hr /></details>

___
# <code>IExomiaWebBrowser</code>

Interface for exomia web browser.
```csharp
public interface Exomia.CEF.IExomiaWebBrowser
    : IComponent, IInitializable, IInputHandler, IRawInputHandler

```

## Properties

<details><summary><code>String</code> Address</summary><h3>Summary:</h3><p>Gets the address.</p><hr /></details>
<details><summary><code>Texture</code> Texture</summary><h3>Summary:</h3><p>Gets the texture.</p><hr /></details>

___
## Methods

<details><summary><code>T</code> AddUiCallback(<code>String</code> name, <code>T</code> item)</summary><h3>Summary:</h3><p>Adds a user interface callback item.</p><h3>Parameter:</h3><p><ul><li><code>name</code> - The name.</li><li><code>item</code> - The item.</li></ul></p><hr /></details>
<details><summary><code>void</code> CloseDevTools()</summary><h3>Summary:</h3><p>Closes development tools.</p><hr /></details>
<details><summary><code>IUiActionHandler</code> CreateJsUiActions()</summary><h3>Summary:</h3><p>Creates js user interface actions.</p><hr /></details>
<details><summary><code>void</code> Load(<code>String</code> url)</summary><h3>Summary:</h3><p>Loads the given document.</p><h3>Parameter:</h3><p><ul><li><code>url</code> - The URL to load.</li></ul></p><hr /></details>
<details><summary><code>void</code> SetJsUiStore(<code>IJsUiStore</code> jsUiStore)</summary><h3>Summary:</h3><p>Sets the js user interface store.</p><h3>Parameter:</h3><p><ul><li><code>jsUiStore</code> - The js user interface store.</li></ul></p><hr /></details>
<details><summary><code>void</code> SetUiInputHandler(<code>IInputHandler</code> inputHandler)</summary><h3>Summary:</h3><p>Set the user interface input handler.</p><h3>Parameter:</h3><p><ul><li><code>inputHandler</code> - The input handler.</li></ul></p><hr /></details>
<details><summary><code>void</code> ShowDevTools()</summary><h3>Summary:</h3><p>Opens development tools.</p><hr /></details>

___
