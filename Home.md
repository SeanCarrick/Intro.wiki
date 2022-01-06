  An application base class for simple or complex GUIs with one primary JFrame
  and an options dialog. By default, this application's `mainFrame` is set up
  as a multiple document interface (MDI) application, and has a 
`javax.swing.JDesktopPane` already in place for use. However, if a docking
  library is desired for docking windows, the overriding class may add the
  docking desktop component as the desktop component via the `setDesktopComponent`
  method.
 
  This class takes care of component property injection, exit processing, and
  saving/restoring session state in a way that's appropriate for simple
  single-frame applications. The application's JFrame is created automatically,
  with a WindowListener that calls exit() when the window is closed. Session
  state is stored when the application shuts down, and restored when the GUI is
  shown.
 
  To use `PlatformApplication`, one need only override `startup`, create the
  GUI's main panel, and apply `show` to that.
 
  Here's an example:
```java
 *class MyApplication extends PlatformApplication {
   	@Override 
	protected void startup() {
       show(new JLabel("Hello World"));
   }
 }
``` The call to `show` in this example creates a JFrame (named
"mainFrame"), that contains the "Hello World" JLabel. Before the frame is
  made visible, the properties of all of the components in the hierarchy are
  initialized with
{@link ResourceMap#injectComponents ResourceMap.injectComponents} and then
  restored from saved session state (if any) with
{@link SessionStorage#restore SessionStorage.restore}. When the application
 shuts down, session state is saved.

 A more realistic tiny example would rely on a ResourceBundle for the JLabel's
 string and the main frame's title. The automatic injection step only
 initializes the properties of named components, so:
 ```java
 class MyApplication extends PlatformApplication {
    @Override 
	protected void startup() {
         JLabel label = new JLabel();
         label.setName("label");
         show(label);
     }
 }
 ``` The ResourceBundle should contain definitions for all of the standard
 Application resources, as well the main frame's title and the label's text.
 Note that the JFrame that's implicitly created by the `show` method is named
 "mainFrame".
 ```java
 # resources/MyApplication.properties
 Application.id = MyApplication
 Application.title = My Hello World Application
 Application.version = 1.0
 Application.vendor = GS United Labs
 Application.vendorId = GS
 Application.homepage = https://gs-unitedlabs.com
 Application.description =  An example of PlatformApplication
 Application.lookAndFeel = system

 mainFrame.title = ${Application.title} ${Application.version}
 label.text = Hello World
 ```
