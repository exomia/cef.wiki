# <code>CefWrapper</code>

<br />                A cef wrapper for clean initialization and shutdown.<br />
```csharp
public class Exomia.CEF.CefWrapper
    : IDisposable

```

## Methods

<details><summary><code>void</code> Dispose()</summary><h3>Summary:</h3><p><br />                Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged/managed resources.<br /></p><hr /></details>

___
## Static Methods

<details><summary><code>IDisposable</code> Create()</summary><h3>Summary:</h3><p><br />                Creates a new <a href="Exomia.CEF#cefwrapper">Exomia.CEF.CefWrapper</a>.<br /></p><hr /></details>

___
# <code>IExomiaWebBrowser</code>

<br />                Interface for exomia web browser.<br />
```csharp
public interface Exomia.CEF.IExomiaWebBrowser
    : IComponent, IInitializable, IInputHandler, IRawInputHandler

```

## Properties

<details><summary><code>String</code> Address</summary><h3>Summary:</h3><p><br />                Gets the address.<br /></p><hr /></details>
<details><summary><code>Texture</code> Texture</summary><h3>Summary:</h3><p><br />                Gets the texture.<br /></p><hr /></details>

___
## Methods

<details><summary><code>T</code> AddUiCallback(<code>String</code> name, <code>T</code> item)</summary><h3>Summary:</h3><p><br />                Adds a user interface callback item.<br /></p><h3>Parameter:</h3><p><ul><li><code>name</code> - The name.</li><li><code>item</code> - The item.</li></ul></p><hr /></details>
<details><summary><code>void</code> CloseDevTools()</summary><h3>Summary:</h3><p><br />                Closes development tools.<br /></p><hr /></details>
<details><summary><code>IUiActionHandler</code> CreateJsUiActions()</summary><h3>Summary:</h3><p><br />                Creates js user interface actions.<br /></p><hr /></details>
<details><summary><code>void</code> Load(<code>String</code> url)</summary><h3>Summary:</h3><p><br />                Loads the given document.<br /></p><h3>Parameter:</h3><p><ul><li><code>url</code> - The URL to load.</li></ul></p><hr /></details>
<details><summary><code>void</code> SetUiInputHandler(<code>IInputHandler</code> inputHandler)</summary><h3>Summary:</h3><p><br />                Set the user interface input handler.<br /></p><h3>Parameter:</h3><p><ul><li><code>inputHandler</code> - The input handler.</li></ul></p><hr /></details>
<details><summary><code>void</code> ShowDevTools()</summary><h3>Summary:</h3><p><br />                Opens development tools.<br /></p><hr /></details>

___
