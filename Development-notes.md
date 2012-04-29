# User interface

## Options

### Pure Java

* Swing
    * Pros: Pure Java, very widely used, mature
    * Cons: Often looks clunky and dated
    * See also: [Miglayout](http://www.miglayout.com/) (layout engine), [Seaglass](http://code.google.com/p/seaglass/) (look and feel), [Nimbus](http://docs.oracle.com/javase/tutorial/uiswing/lookandfeel/nimbus.html) (look and feel), [Web](http://weblookandfeel.com/) (look and feel), [Advice #1](http://stackoverflow.com/questions/2202699/how-to-make-good-gui-design-in-swing), 

* JavaFX
    * Pros: Pure Java, more lightweight than Swing, can be made look a lot nicer than Swing, can be stylized using CSS - better for designers, the future of Java GUIs(?)
    * Cons: Still very young and not as mature as Swing, additional requirements on JRE, still proprietary
    * Cons: The word on the street is that JavaFX has failed to gain market penetration
    * Cons: I've heard there is no Linux support, this is fairly fatal if true

* [Apache Pivot](http://pivot.apache.org/)
    * Pros: Looks good, may not require web browser
    * Cons: Relatively obscure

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

* [GWT](https://developers.google.com/web-toolkit/)
    * Pros: Looks good
    * Cons: Complicated build process, requires web browser

* [Vaadin](https://vaadin.com/home) (based on GWT)
    * Pros: Looks good, simpler build process than GWT (I think)
    * Cons: requires web browser, relatively obscure