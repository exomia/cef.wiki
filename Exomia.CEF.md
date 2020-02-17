# <code>CefSettingsWrapper</code>

A cef settings wrapper. This class cannot be inherited.
```csharp
public class Exomia.CEF.CefSettingsWrapper
    : IDisposable

```

## Constructors

<details><summary><code>.ctor</code> CefSettingsWrapper(<code>CefSettings</code> cefSettings)</summary><h3>Summary:</h3><p>Initializes a new instance of the  class.</p><h3>Parameter:</h3><p><ul><li><code>cefSettings</code> - The cef settings.</li></ul></p><hr /></details>

___
## Properties

<details><summary><code>CefSettings</code> Settings</summary><h3>Summary:</h3><p>The cef settings.</p><hr /></details>

___
# <code>CefWrapper</code>

A cef wrapper for clean initialization and shutdown.
```csharp
public class Exomia.CEF.CefWrapper
    : IDisposable

```

## Methods

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> Dispose()<br /></dl>

___
## Static Methods

<details><summary><code>IDisposable</code> Create(<code>Action<CefSettingsWrapper></code> overrideCefSettings = null)</summary><h3>Summary:</h3><p>Creates a new .</p><h3>Parameter:</h3><p><ul><li><code>overrideCefSettings</code> - (Optional) Override cef settings.</li></ul></p><hr /></details>

___
# <code>ExomiaWebBrowser</code>

An exomia web browser. This class cannot be inherited.
```csharp
public class Exomia.CEF.ExomiaWebBrowser
    : ChromiumWebBrowser, IRenderWebBrowser, IWebBrowserInternal, IWebBrowser, IDisposable, IExomiaWebBrowser, IComponent, IInitializable, IInputHandler, IRawInputHandler

```

## Methods

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>void</code> Dispose(<code>Boolean</code> disposing)<br /></dl>

___
## Static Methods

<details><summary><code>IExomiaWebBrowser</code> Create(<code>String</code> name, <code>String</code> baseUrl = about:blank, <code>Boolean</code> debug = False)</summary><h3>Summary:</h3><p>Creates an new instance of .</p><h3>Parameter:</h3><p><ul><li><code>name</code> - The name.</li><li><code>baseUrl</code> - (Optional) URL of the base.</li><li><code>debug</code> - (Optional) True to debug.</li></ul></p><hr /></details>

___
# <code>IExomiaWebBrowser</code>

Interface for exomia web browser.
```csharp
public interface Exomia.CEF.IExomiaWebBrowser
    : IWebBrowser, IDisposable

```

## Properties

<details><summary><code>IInputHandler</code> InputHandler</summary><h3>Summary:</h3><p>Gets the input handler.</p><hr /></details>
<details><summary><code>Texture</code> Texture</summary><h3>Summary:</h3><p>Gets the texture.</p><hr /></details>

___
## Methods

<details><summary><code>T</code> AddUiCallback(<code>String</code> name, <code>T</code> item)</summary><h3>Summary:</h3><p>Adds a user interface callback item.</p><h3>Parameter:</h3><p><ul><li><code>name</code> - The name.</li><li><code>item</code> - The item.</li></ul></p><hr /></details>
<details><summary><code>IUiActionHandler</code> CreateJsUiActions()</summary><h3>Summary:</h3><p>Creates js user interface actions.</p><hr /></details>
<details><summary><code>void</code> SetJsUiStore(<code>IJsUiStore</code> jsUiStore)</summary><h3>Summary:</h3><p>Sets the js user interface store.</p><h3>Parameter:</h3><p><ul><li><code>jsUiStore</code> - The js user interface store.</li></ul></p><hr /></details>
<details><summary><code>void</code> SetUiInputHandler(<code>IInputHandler</code> inputHandler)</summary><h3>Summary:</h3><p>Set the user interface input handler.</p><h3>Parameter:</h3><p><ul><li><code>inputHandler</code> - The input handler.</li></ul></p><hr /></details>

___
