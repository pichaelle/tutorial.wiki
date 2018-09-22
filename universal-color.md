```Python

class RGB():
    def __init__(self, *args):
        if args:
            if ((len(args) == 1) and isinstance(args[0], tuple)
                    and all(isinstance(i, int) for i in args[0]) and all(0 <= i < 256 for i in args[0])):
                self._r, self._g, self._b = args[0][0], args[0][1], args[0][2]
                self._code = f'#{self.r:02x}{self.g:02x}{self.b:02x}'
            elif len(args) == 3:
                self._r, self._g, self._b = args[0], args[1], args[2]
                self._code = f'#{self.r:02x}{self.g:02x}{self.b:02x}'
            else:
                raise ValueError(args)
        else:
            self._r, self._g, self._b = 0, 0, 0
            self._code = f'#000000'

    @property
    def r(self):
        return self._r

    @property
    def g(self):
        return self._g

    @property
    def b(self):
        return self._b

    @property
    def rgb(self):
        return self._r, self._g, self._b

    @property
    def code(self):
        return self._code


red = RGB(255, 75, 0)
yellow = RGB(255, 241, 0)
green = RGB(3, 175, 122)
blue = RGB(0, 90, 255)
skyblue = RGB(77, 196, 255)
pink = RGB(255, 128, 130)
orange = RGB(246, 170, 0)
purple = RGB(153, 0, 153)
brown = RGB(128, 64, 0)

pastelpink = RGB(255, 202, 191)
cream = RGB(255, 255, 128)
pastelyellowgreen = RGB(216, 242, 85)
pastelskyblue = RGB(191, 228, 255)
beige = RGB(255, 202, 128)
pastelgreen = RGB(119, 217, 168)
pastelpurple = RGB(201, 172, 230)

white = RGB(255, 255, 255)
pastelgrey = RGB(200, 200, 203)
grey = RGB(132, 145, 158)
black = RGB(0, 0, 0)
```