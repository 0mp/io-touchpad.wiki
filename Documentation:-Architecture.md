## Architecture 4 + 1

Views of architecture are based on "4 + 1 architecture" idea, with omitted fourth view called "The Physical Architecture". 

### Logical View
All main modules and connections between them. 
<br>Module diagram: [Diagram_modules](https://drive.google.com/file/d/0B03MQjW6H32AR0dkT3hmcU5VX3c/view?usp=sharing)

### Proccess View
Communication between threads.
<br>Concurrency diagram: [Diagram_concurrency](https://drive.google.com/file/d/0B03MQjW6H32ARFVCN3R3bWNsUTA/view?usp=sharing)

Communication of whole program during usage.
<br>Communication diagram : [Diagram_communication](https://drive.google.com/file/d/0B03MQjW6H32ATXF1eTF5QTBoa0E/view?usp=sharing)

### Development view (subsystem decomposition)

Layer style diagram, where all modules can only depend on modules from layers before or equal to them.
<br>Layer diagram: [Diagram_dependencies](https://drive.google.com/file/d/0B03MQjW6H32AbFhmQmlJMFBLWEE/view?usp=sharing)

## Resources

* [About the 4+1 view model.](http://www.sparxsystems.com/downloads/whitepapers/FCGSS_US_WP_Applying_4+1_w_UML2.pdf)

