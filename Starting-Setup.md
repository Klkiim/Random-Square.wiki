If you want to see all program clik in[Sketch.js](https://github.com/Klkiim/Random-Square/blob/master/sketch.js)

If you want to see all the setup program click in[Setup.js](https://github.com/Klkiim/Random-Square/blob/master/setup.js)

`function setup() {`          

  `createCanvas(800, 800);`   I create a canvas with 800 * 800 pixels

  `colorMode(HSB);`           I set the color mode in HSB because its easier to stay with the same color range.

  `x=random(100,300);`        I set the variable x to be random between the 100 and the 300 horizontal pixels.

  `y=random(100,300);`        I set the variable y to be random between the 100 and the 300 vertical pixels.

  `xx= random(-10,10);`       I set the initial horizontal movement of the square between -10 and 10 pixels per frame.

  `yy= random(-10,10);`       I set the initial vertical movement of the square between -10 and 10 pixels per frame.

  `c= random(0,360);`         I set the first color of the color range that will work with the program.

  `ss= random(1,5);`          I create a 25% variable to become the dark program of my program.

  `if(ss<2){`                 

    `background(0,100,0);`    If this 25% is the one that will work the backgrounds becomes black.

  `}`

`}`
