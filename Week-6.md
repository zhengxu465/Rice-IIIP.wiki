用`type()`检查object的类型，以判断是不是想用的class

> remember that if you try to call a method and get an AttributeError you should check the type of the object (using type()) to make sure it is the type of object you think it is. Unfortunately, Python cannot read your mind and convert objects from one type to the type you want them to have.


codeclinicinteractivepython@online.rice.edu

先把每一个class做出来，然后用temple测试

> There are no hard and fast rules about what should and should not be implemented as a class. You need to think about how you are going to use (and reuse) the code that you are writing. When designing a class, you need to think about both the data and the behaviors (methods) the class will have.


如要用dropbox的地址，需要在地址后面加上`?dl=1` 

    def draw(self, canvas, loc):
        i = RANKS.index(self.rank)
        j = SUITS.index(self.suit)
        card_pos = [CARD_CENTER[0] + i * CARD_SIZE[0],CARD_CENTER[1] + j * CARD_SIZE[1]]
        canvas.draw_image(card_image, card_pos, CARD_SIZE, loc, CARD_SIZE)


list的长度`len(list)`