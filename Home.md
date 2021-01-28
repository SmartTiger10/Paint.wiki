Welcome to the Paint wiki!









var a = 0;
var b = 0;
var c = 0;
var circlesize = 10;
var star = getImage("cute/Star");
var winston = getImage("creatures/Winston");
var heart = getImage("cute/Heart");
var bush = getImage("cute/TreeShort");
var boy = getImage("cute/CharacterBoy");
var girl = getImage("cute/CharacterPinkGirl");
var gem = getImage("cute/GemBlue");
var gemorange = getImage("cute/GemOrange");
var rock = getImage("cute/Rock");
var chest = getImage("cute/ChestClosed");
var whattool = 0;
var dropdown = 0;
var cheststamp = 0;
var boystamp = 0;
var girlstamp = 0;
var starstamp = 0;
var heartstamp = 0;
var bushstamp = 0;
var gemstamp = 0;
var gemorangestamp = 0;
var rockstamp = 0;





var draw = function () {
    
//color buttons
    fill(0, 0, 0);
    rect(0,0,10,10);
    fill(255, 0, 0);
    rect(0,10,10,10);
    fill(213, 0, 255);
    rect(0,20,10,10);
    fill(0, 0, 255);
    rect(0,30,10,10);
    fill(0, 247, 255);
    rect(0,40,10,10);
    fill(13, 255, 0);
    rect(0,50,10,10);
    fill(255, 234, 0);
    rect(0,60,10,10);
    fill(0, 0, 0);
    stroke(0, 0, 0);
    strokeWeight(1);
    line(0,20,10,20);
    line(0,30,10,30);
    line(0,40,10,40);
    line(0,50,10,50);
    line(0,60,10,60);
    line(0,0,0,70);
    line(10,0,10,70);
    line(0,70,10,70);



//arrows to change brush size
    noStroke();
    fill(70, 138, 88);
    triangle(5,80,0,90,10,90);
    triangle(5,105,0,95,10,95);


//eraser
    fill(245, 71, 190);
    quad(0,120,3,110,10,110,7,120);
    fill(0, 0, 0);


//paintbrush
    fill(0, 0, 0);
    quad(8,130,10,130,2,145,4,145);
    fill(199, 159, 0);
    quad(2,145,4,145,2,150,0,150);


//spraypaint
    strokeWeight(1);
    stroke(0, 0, 0);
    fill(0, 0, 0);
    quad(1,155,10,155,10,165,1,165);
    fill(214, 58, 58);
    quad(1,165,10,165,10,185,1,185);

//bomb
    noStroke();
    fill(0, 0, 0);
    ellipse(6,205,10,10);
    stroke(0, 0, 0);
    line(5,200,7,197);
    fill(255, 223, 61);
    noStroke();
    ellipse(9,197,2,2);

noStroke();

//code to make the color, eraser, and size changer buttons work
    if (mouseIsPressed && mouseX>0 && mouseX<10 && mouseY>0 && mouseY<10) {
        a = 0;
        b = 0;
        c = 0;
    }
    
    if (mouseIsPressed && mouseX>0 && mouseX<10 && mouseY>10 && mouseY<20) {
        a = 255;
        b = 0;
        c = 0;
    }

    if (mouseIsPressed && mouseX>0 && mouseX<10 && mouseY>20 && mouseY<30) {
        a = 213;
        b = 0;
        c = 255;
    }
    
    if (mouseIsPressed && mouseX>0 && mouseX<10 && mouseY>30 && mouseY<40) {
        a = 0;
        b = 0;
        c = 255;
    }
    
    if (mouseIsPressed && mouseX>0 && mouseX<10 && mouseY>40 && mouseY<50) {
        a = 0;
        b = 247;
        c = 255;
    }
    
    if (mouseIsPressed && mouseX>0 && mouseX<10 && mouseY>50 && mouseY<60) {
        a = 13;
        b = 255;
        c = 0;
    }
    
    if (mouseIsPressed && mouseX>0 && mouseX<10 && mouseY>60 && mouseY<70) {
        a = 255;
        b = 234;
        c = 0;
    }
    
    if (mouseIsPressed && mouseX>0 && mouseX<10 && mouseY>110 && mouseY<120) {
        a = 255;
        b = 255;
        c = 255;
        whattool = 0;
    }
    
    if (mouseIsPressed && mouseX>0 && mouseX<10 && mouseY>80 && mouseY<90) {
        circlesize = circlesize + 1;
    }
    
    if (mouseIsPressed && mouseX>0 && mouseX<10 && mouseY<105 && mouseY>95) {
        circlesize = circlesize - 1;
    }
    
    if (circlesize < 1) {
        circlesize = 1;
    }
    
    if (mouseIsPressed && mouseX>0 && mouseX<10 && mouseY<105 && mouseY>95) {
        circlesize = circlesize - 1;
    }

 
//code to make the dropdown box for the stamps
    if (mouseIsPressed && mouseX>0 && mouseX<10 && mouseY<250 && mouseY>240 && dropdown === 0) {
        dropdown = 1;
    }

    if (dropdown === 1) {
        fill(189, 189, 189);
        rect(0,239,10,150);
        fill(0, 0, 0);
        triangle(5,375,0,385,10,385);
        image(boy,0,250,10,20);
        image(girl,0,265,10,20);
        image(star,0,280,10,20);
        image(heart,0,295,10,20);
        image(bush,0,310,10,20);
        image(gem,0,325,10,20);
        image(gemorange,0,340,10,20);
        image(rock,0,355,10,20);
        image(chest,1,237,8,15);
    }

    if (mouseIsPressed && mouseX>0 && mouseX<10 && mouseY>375 && mouseY<385 && dropdown === 1) {
        dropdown = 0;
    }
    
    if (dropdown === 0) {
        fill(255, 255, 255);
        rect(0,239,10,150);
        fill(0, 0, 0);
        triangle(5,250,0,240,10,240);
    }
    
    
    
//code to make the chest stamp work    
    if (dropdown === 1 && mouseX>0 && mouseX<10 && mouseY>237 && mouseY<252 && mouseIsPressed) {
        boystamp = 0;
        cheststamp = 1;
        girlstamp = 0;
        starstamp = 0;
        heartstamp = 0;
        bushstamp = 0;
        gemstamp = 0;
        gemorangestamp = 0;
        rockstamp = 0;
        whattool = 1;
    }
    
    if (cheststamp === 1 && mouseIsPressed && mouseX>10 && whattool ===1) {
        whattool = 1;
        image(chest,mouseX - circlesize/2,mouseY-circlesize/2,circlesize,circlesize);
    }


//code to make the boy stamp work
    if (dropdown === 1 && mouseX>0 && mouseX<10 && mouseY>250 &mouseY<265 && mouseIsPressed) {
        boystamp = 1;
        cheststamp = 0;
        girlstamp = 0;
        starstamp = 0;
        heartstamp = 0;
        bushstamp = 0;
        gemstamp = 0;
        gemorangestamp = 0;
        rockstamp = 0;
        whattool = 1;
    }
    
    if (boystamp === 1 && mouseIsPressed && mouseX>10 && whattool ===1) {
        whattool = 1;
        image(boy,mouseX - circlesize/2,mouseY-circlesize,circlesize,2*circlesize);
    }


//code to make the girl stamp work
    if(dropdown === 1 && mouseX>0 &&mouseX<10 && mouseY>265 && mouseY<280 && mouseIsPressed) {
        boystamp = 0;
        cheststamp = 0;
        girlstamp = 1;
        starstamp = 0;
        heartstamp = 0;
        bushstamp = 0;
        gemstamp = 0;
        gemorangestamp = 0;
        rockstamp = 0;
        whattool = 1;
    }
    
    if (girlstamp === 1 && mouseIsPressed && mouseX>10 && whattool ===1) {
        whattool = 1;
        image(girl,mouseX - circlesize/2,mouseY - circlesize,circlesize,2*circlesize);
    }
    

//code to make the star stamp work
    if(dropdown === 1 && mouseX>0 &&mouseX<10 && mouseY>280 && mouseY<295 && mouseIsPressed) {
        boystamp = 0;
        cheststamp = 0;
        girlstamp = 0;
        starstamp = 1;
        heartstamp = 0;
        bushstamp = 0;
        gemstamp = 0;
        gemorangestamp = 0;
        rockstamp = 0;
        whattool = 1;
    }
    
    if (starstamp === 1 && mouseIsPressed && mouseX>10 && whattool ===1) {
        whattool = 1;
        image(star,mouseX - circlesize/2,mouseY - circlesize,circlesize,2*circlesize);
    }
    

//code to make the heart stamp work
    if(dropdown === 1 && mouseX>0 &&mouseX<10 && mouseY>295 && mouseY<310 && mouseIsPressed) {
        boystamp = 0;
        cheststamp = 0;
        girlstamp = 0;
        starstamp = 0;
        heartstamp = 1;
        bushstamp = 0;
        gemstamp = 0;
        gemorangestamp = 0;
        rockstamp = 0;
        whattool = 1;
    }
    
    if (heartstamp === 1 && mouseIsPressed && mouseX>10 && whattool ===1) {
        whattool = 1;
        image(heart,mouseX - circlesize/2,mouseY-circlesize,circlesize,2*circlesize);
    }



//code to make the bush stamp work;
if(dropdown === 1 && mouseX>0 &&mouseX<10 && mouseY>310 && mouseY<325 && mouseIsPressed) {
        boystamp = 0;
        cheststamp = 0;
        girlstamp = 0;
        starstamp = 0;
        heartstamp = 0;
        bushstamp = 1;
        gemstamp = 0;
        gemorangestamp = 0;
        rockstamp = 0;
        whattool = 1;
    }
    
    if (bushstamp === 1 && mouseIsPressed && mouseX>10 && whattool ===1) {
        whattool = 1;
        image(bush,mouseX - circlesize/2,mouseY - circlesize,circlesize,2*circlesize);
    }



//code to make the blue gem stamp work
if(dropdown === 1 && mouseX>0 &&mouseX<10 && mouseY>325 && mouseY<340 && mouseIsPressed) {
        boystamp = 0;
        cheststamp = 0;
        girlstamp = 0;
        starstamp = 0;
        heartstamp = 0;
        bushstamp = 0;
        gemstamp = 1;
        gemorangestamp = 0;
        rockstamp = 0;
        whattool = 1;
    }
    
    if (gemstamp === 1 && mouseIsPressed && mouseX>10 && whattool ===1) {
        whattool = 1;
        image(gem,mouseX - circlesize/2,mouseY - circlesize,circlesize,2*circlesize);
    }



//code to make the orange gem stamp work
if(dropdown === 1 && mouseX>0 &&mouseX<10 && mouseY>340 && mouseY<355 && mouseIsPressed) {
        boystamp = 0;
        cheststamp = 0;
        girlstamp = 0;
        starstamp = 0;
        heartstamp = 0;
        bushstamp = 0;
        gemstamp = 0;
        gemorangestamp = 1;
        rockstamp = 0;
        whattool = 1;
    }
    
    if (gemorangestamp === 1 && mouseIsPressed && mouseX>10 && whattool ===1) {
        whattool = 1;
        image(gemorange,mouseX - circlesize/2,mouseY - circlesize,circlesize,2*circlesize);
    }



//code to make the rock stamp work
if(dropdown === 1 && mouseX>0 &&mouseX<10 && mouseY>355 && mouseY<370 && mouseIsPressed) {
        boystamp = 0;
        cheststamp = 0;
        girlstamp = 0;
        starstamp = 0;
        heartstamp = 0;
        bushstamp = 0;
        gemstamp = 0;
        gemorangestamp = 0;
        rockstamp = 1;
        whattool = 1;
    }
    
    if (rockstamp === 1 && mouseIsPressed && mouseX>10 && whattool === 1) {
        image(rock,mouseX - circlesize/2,mouseY - circlesize,circlesize,2*circlesize);
    }




//code to make the mouse paint
    fill(a, b, c);

    if (mouseIsPressed && mouseX>10 && mouseY>10 && whattool === 0) {
        ellipse(mouseX,mouseY,circlesize,circlesize);
    }



//code to make the paint brush work
    if(mouseIsPressed && mouseX>0 &&mouseX<10 && mouseY>130 && mouseY<150) {
        whattool = 0;
    }
    
    
    
//code to make the spray paint work
    if(mouseIsPressed && mouseX>0 && mouseX<10 && mouseY>155 && mouseY<185) {
        whattool = 2;
    }
    
    if(whattool === 2 && mouseIsPressed && mouseX>circlesize) {
        fill(a, b, c);
        ellipse(mouseX,mouseY,circlesize/2,circlesize/2);
        ellipse(mouseX + (random(-circlesize,circlesize)),mouseY + (random(-circlesize,circlesize)), circlesize/2, circlesize/2);
        ellipse(mouseX + (random(-circlesize,circlesize)),mouseY + (random(-circlesize,circlesize)), circlesize/2, circlesize/2);
        ellipse(mouseX + (random(-circlesize,circlesize)),mouseY + (random(-circlesize,circlesize)), circlesize/2, circlesize/2);
        ellipse(mouseX + (random(-circlesize,circlesize)),mouseY + (random(-circlesize,circlesize)), circlesize/2, circlesize/2);
        ellipse(mouseX + (random(-circlesize,circlesize)),mouseY + (random(-circlesize,circlesize)), circlesize/2, circlesize/2);
        ellipse(mouseX + (random(-circlesize,circlesize)),mouseY + (random(-circlesize,circlesize)), circlesize/2, circlesize/2);
        
    }
    
//code to make the reset (bomb) button work
if (mouseIsPressed && mouseX>0 && mouseX<10 && mouseY>197 && mouseY<210) {
    fill(255, 255, 255);
    rect(-1,-1,401,401);
}
};
