# User interface

## Options

### Pure Java

* Swing
    * Pros: Pure Java, very widely used, mature
    * Cons: Often looks clunky and dated
    * See also: [Miglayout](http://www.miglayout.com/) (layout engine), [Seaglass](http://code.google.com/p/seaglass/) (look and feel), [Nimbus](http://docs.oracle.com/javase/tutorial/uiswing/lookandfeel/nimbus.html) (look and feel)

### Native

* [QT](http://qt-jambi.org/)
    * Pros: Looks good, uses native widgets, Bitcoin client uses it
    * Cons: Requires non-Java dependencies, seriously complicating build and deployment

* [SWT](http://www.eclipse.org/swt/)
    * Pros: Looks fairly good, uses native widgets
    * Cons: Requires non-Java dependencies, seriously complicating build and deployment
    * See also:
        * [JFace](http://wiki.eclipse.org/index.php/JFace)

### Web-browser based

* [Apache Pivot](http://pivot.apache.org/)
    * Pros: Looks good, may not require web browser
    * Cons: Relatively obscure

* [GWT](https://developers.google.com/web-toolkit/)
    * Pros: Looks good
    * Cons: Complicated build process, requires web browser

* [Vaadin](https://vaadin.com/home) (based on GWT)
    * Pros: Looks good, simpler build process than GWT (I think)
    * Cons: requires web browser, relatively obscure