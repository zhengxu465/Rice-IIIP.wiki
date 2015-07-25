用`type()`检查object的类型，以判断是不是想用的class

> remember that if you try to call a method and get an AttributeError you should check the type of the object (using type()) to make sure it is the type of object you think it is. Unfortunately, Python cannot read your mind and convert objects from one type to the type you want them to have.