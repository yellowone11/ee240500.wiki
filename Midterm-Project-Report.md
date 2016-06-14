# 自動停車系統
## Functionality
1. 能以三軸加速器模擬控制網頁汽車的移動
2. 分為路邊停車以及倒車入庫兩種模式
3. 能夠即時紀錄汽車所在的位置，在停好車後可呼叫自動停車的Function模擬自動停車

## Html 網頁 Code
1.**主頁面**
```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">

<html xmlns>
<head>
     <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <meta name="description" content="" />
    <link href="http://fonts.googleapis.com/css?family=Source+Sans+Pro:200,300,400,600,700,900" rel="stylesheet" />
    <link href="default.css" rel="stylesheet" type="text/css" media="all" />
    <link href="fonts.css" rel="stylesheet" type="text/css" media="all" />
    <!--[if IE 6]><link href="default_ie6.css" rel="stylesheet" type="text/css" /><![endif]-->
</head>
<body>
    <div id="header-wrapper">
    <div id="header" class="container">
    <div id="logo">
      <h1><a>Auto Parking System</a></h1>
        <div id="menu">
        <ul>
            <li class="current_page_item"><a href="#" accesskey="1" title="">Homepage</a></li>
            <li>
            <a href="garage.html" accesskey="2" title="">Reverse into Garage</a></li>
            <li>
            <a href="Street.html" accesskey="3" title="">Street Parking</a></li>
            </ul>
        </div>
    </div>
    </div>
    </div>
    <div id="header-featured"> </div>
	<div id="con">
		<div class = "photo1" align="center">	
				<table cellpadding="100">
				<tr>	
					<td>  <font color="white" size="6">Street Parking</font> <br><br> 
						  <img src="images/parking1.gif"title="Street parking"width="300"height="300"></img>
                    </td>
					<td>  <font color="white"size="6">Reverse into the garage</font> <br><br> 
						  <img src="images/parking2.png"title="Back into the garage"width="300"height="300"></img>
                    </td>
				</tr>
				</table>
			
		</div>
	</div>
	

</body>
</html>

```
2.**路邊停車**
```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">

<html>
<head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <meta name="description" content="" />
    <link href="http://fonts.googleapis.com/css?family=Source+Sans+Pro:200,300,400,600,700,900" rel="stylesheet" />
    <link href="default.css" rel="stylesheet" type="text/css" media="all" />
    <link href="fonts.css" rel="stylesheet" type="text/css" media="all" />
    <bgsound src="https://www.youtube.com/watch?v=QD7U3sGFjjc" loop="-1" autostart="true"></bgsound>
<!--[if IE 6]><link href="default_ie6.css" rel="stylesheet" type="text/css" /><![endif]-->
   <script language="JavaScript">
       
        /////
        var xpath = new Array();
        var ypath = new Array();
        var apath = new Array();
        N =1;
        cnt = 1;
       auto =0;
       //////
		window.onload = function()
		{
			////////////////for canvas
			x = 150;
			y = 300;
			i=1;
			N =N+1;
			xtemp=0;
			ytemp=0;
           
			speed = 2;
			angle = 0;
			mod = 0;
			alert('Please press start to contonue!');
			
			canvas = document.getElementById("canvas");
            test = document.getElementById('test');
			context = canvas.getContext("2d");
			car = new Image();
		    car.src="car.png";		
		    window.addEventListener("keydown", keypress_handler, false);
		    window.addEventListener("keyup", keyup_handler, false);
            var move = setInterval(function(){draw();}, 30);
			////// for  path
			var path = document.getElementById("path");
      		
		};
		
		function draw() 
		{
           
            ////
			N =N+1;
 			context = canvas.getContext("2d");
			xtemp = x;
			ytemp = y;
            ////
			x += (speed*mod) * Math.cos(Math.PI/180 * angle);
			y += (speed*mod) * Math.sin(Math.PI/180 * angle);
            
              if(x<0 || x>canvas.width || y<0 || y>canvas.height )
              {
                x = xtemp;
                y = ytemp;
              }
            ///
            Record();
            ///
			context.clearRect(x-150, y-150, 300, 300);
			context.fillStyle="white";
			context.lineWidth = 3;
			context.strokeRect(355,350,150,240);
			context.save();
			context.translate(x, y);
			context.rotate(Math.PI/180 * angle);
			context.drawImage(car, -(car.width/2), -(car.height/2));	
			context.restore();
			///
			ctx = path.getContext('2d');
            
			if(angle <= 45)
			{
				ctx.fillRect(x,y,2,3);
			}
			else
			{
				ctx.fillRect(x,y,3,2);
			}
			ctx.fillStyle="white";
			ctx.strokeRect(355,350,150,240)
			
      		
        }
		function keyup_handler(event)
		{
			if(event.keyCode == 78 || event.keyCode == 77)
			{
				mod = 0;
			}
		}
		
		function keypress_handler(event)
		{
			console.log(event.keyCode);
			if(event.keyCode == 81)
			{
				mod = 1;
			}
			if(event.keyCode == 87)
			{
				mod = -1;
			}
			if(event.keyCode == 78)
			{
				angle -=3;
			}
			if(event.keyCode == 77)
			{
				angle+=3;
			}
		}
		
      
		function Finish(event)
		{
			if(Math.abs(x-430) < 50 && Math.abs(y-470) < 60)
			{
				alert('well done!');
			}
			else
			{
				alert('sorry you screw up !');
			}
		}
        function Record()
       {
            xpath.push(x);
            ypath.push(y);
            apath.push(angle);   
       }
       function AutoPark(event)
		{
            context.clearRect(0,0,625,600);
            ctx = path.getContext('2d');
			alert('Press any key to start');
            if(cnt != 0)
            {
                var move2 = setInterval(function(){draw2();}, 15);
            }
		}
        function draw2()
		{
            if(cnt == N)
            {
                cnt = 0;
            }
            if(cnt < N)
            {
                
                xp = xpath[cnt];
                yp = ypath[cnt];
                ap = apath[cnt];
                ////
                context.clearRect(xp-150, yp-150, 300, 300);
                context.clearRect(355,350,180,260);
                context.lineWidth = 3;
                context.strokeRect(355,350,150,240);
                context.save();
                context.translate(xp, yp);
                context.rotate(Math.PI/180 * ap);
                context.drawImage(car, -(car.width/2), -(car.height/2));	
                context.restore();
                
                if(ap <= 45)
                {
                    ctx.fillRect(xp,yp,2,3);
                }
                else
                {
                    ctx.fillRect(xp,yp,3,2);
                }
                ctx.fillStyle="red";
                ctx.strokeRect(355,350,150,240)
                cnt =cnt+1;
            }
        }
	    </script>
    	<style type="text/css">
        	#canvas{
                border: 3px solid white;
                margin-top: auto;
        	}
        	#path{
                border: 3px solid white;
                margin-top: auto;
            }
    	</style>
</head>
<body>
    <div id="header-wrapper">
      <div id="header" class="container">
        <div id="logo">
          <h1><a href="#">Auto parking system</a></h1>
    </div>
        <div id="menu">
          <ul>
            <li><a href="index.html" accesskey="1" title="">Homepage</a></li>
            <li class="current_page_item"><a href="#" accesskey="2" title="">Reverse into Garage</a></li>
            <li><a href="Street.html" accesskey="3" title="">Street Parking</a></li>
          </ul>
        </div>
      </div>
    </div>
	<div>
       <div id="header-featured"> </div>
        <center>
		<canvas id="canvas" width="625" height="600"></canvas>
		<canvas id="path" width="625" height="600"></canvas>
        </center>

	</div>
	   
			<div margin = "100" align="center">
                 <input type="button" onclick = "AutoPark()" value = "Auto Parking" name="AT" style="width:100px;height:60px;">
                <input type="button" onclick = "Finish()" value = " Check" name="Finish" style="width:100px;height:60px;">    
    </div>
	<embed src="background_music..mp3" autostart=true hidden=true>

</body>
</html>
```
3.**倒車入庫**
```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">

<html>
<head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <meta name="description" content="" />
    <link href="http://fonts.googleapis.com/css?family=Source+Sans+Pro:200,300,400,600,700,900" rel="stylesheet" />
    <link href="default.css" rel="stylesheet" type="text/css" media="all" />
    <link href="fonts.css" rel="stylesheet" type="text/css" media="all" />
    <bgsound src="https://www.youtube.com/watch?v=QD7U3sGFjjc" loop="-1" autostart="true"></bgsound>
<!--[if IE 6]><link href="default_ie6.css" rel="stylesheet" type="text/css" /><![endif]-->
   <script language="JavaScript">
       
        /////
        var xpath = new Array();
        var ypath = new Array();
        var apath = new Array();
        N =1;
        cnt = 1;
       auto =0;
       //////
		window.onload = function()
		{
			////////////////for canvas
			x = 150;
			y = 300;
			i=1;
			N =N+1;
			xtemp=0;
			ytemp=0;
           
			speed = 5;
			angle = 0;
			mod = 0;
			alert('Please press start to contonue!');
			
			canvas = document.getElementById("canvas");
            test = document.getElementById('test');
			context = canvas.getContext("2d");
			car = new Image();
		    car.src="car.png";		
		    window.addEventListener("keydown", keypress_handler, false);
		    window.addEventListener("keyup", keyup_handler, false);
            var move = setInterval(function(){draw();}, 30);
			////// for  path
			var path = document.getElementById("path");
      		
		};
		
		function draw()
		{
           
            ////
			N =N+1;
 			context = canvas.getContext("2d");
			xtemp = x;
			ytemp = y;
            ////
			x += (speed*mod) * Math.cos(Math.PI/180 * angle);
			y += (speed*mod) * Math.sin(Math.PI/180 * angle);
            
              if(x<0 || x>canvas.width || y<0 || y>canvas.height )
              {
                x = xtemp;
                y = ytemp;
              }
            ///
            Record();
            ///
			context.clearRect(x-150, y-150, 300, 300);
			context.fillStyle="white";
			context.lineWidth = 3;
			context.strokeRect(355,350,240,150);
			context.save();
			context.translate(x, y);
			context.rotate(Math.PI/180 * angle);
			context.drawImage(car, -(car.width/2), -(car.height/2));	
			context.restore();
			///
			ctx = path.getContext('2d');
            
			if(angle <= 45)
			{
				ctx.fillRect(x,y,2,3);
			}
			else
			{
				ctx.fillRect(x,y,3,2);
			}
			ctx.fillStyle="white";
			ctx.strokeRect(355,350,240,150)
			
      		
        }
		function keyup_handler(event)
		{
			if(event.keyCode == 78 || event.keyCode == 77)
			{
				mod = 0;
			}
		}
		
		function keypress_handler(event)
		{
			console.log(event.keyCode);
			if(event.keyCode == 81)
			{
				mod = 1;
			}
			if(event.keyCode == 87)
			{
				mod = -1;
			}
			if(event.keyCode == 78)
			{
				angle -=3;
			}
			if(event.keyCode == 77)
			{
				angle+=3;
			}
		}
		
      
		function Finish(event)
		{
			if(Math.abs(x-430) < 60 && Math.abs(y-450) < 50)
			{
				alert('well done!');
			}
			else
			{
				alert('sorry you screw up !');
			}
		}
        function Record()
       {
            xpath.push(x);
            ypath.push(y);
            apath.push(angle);   
       }
       function AutoPark(event)
		{
            context.clearRect(0,0,625,600);
            ctx = path.getContext('2d');
			alert('Press any key to start');
            if(cnt != 0)
            {
                var move2 = setInterval(function(){draw2();}, 15);
            }
		}
        function draw2()
		{
            if(cnt == N)
            {
                cnt = 0;
            }
            if(cnt < N)
            {
                
                xp = xpath[cnt];
                yp = ypath[cnt];
                ap = apath[cnt];
                ////
                context.clearRect(xp-150, yp-150, 300, 300);
                context.clearRect(355,350,260,180);
                context.lineWidth = 3;
                context.strokeRect(355,350,240,150);
                context.save();
                context.translate(xp, yp);
                context.rotate(Math.PI/180 * ap);
                context.drawImage(car, -(car.width/2), -(car.height/2));	
                context.restore();
                
                if(ap <= 45)
                {
                    ctx.fillRect(xp,yp,2,3);
                }
                else
                {
                    ctx.fillRect(xp,yp,3,2);
                }
                ctx.fillStyle="red";
                ctx.strokeRect(355,350,240,150)
                cnt =cnt+1;
            }
        }
	    </script>
    	<style type="text/css">
        	#canvas{
                border: 3px solid white;
                margin-top: auto;
        	}
        	#path{
                border: 3px solid white;
                margin-top: auto;
            }
    	</style>
</head>
<body>
    <div id="header-wrapper">
      <div id="header" class="container">
        <div id="logo">
          <h1><a href="#">Auto parking system</a></h1>
    </div>
        <div id="menu">
          <ul>
            <li><a href="index.html" accesskey="1" title="">Homepage</a></li>
            <li><a href="garage.html" accesskey="2" title="">Reverse into Garage</a></li>
            <li class="current_page_item"><a href="#" accesskey="3" title="">Street Parking</a></li>
          </ul>
        </div>
      </div>
    </div>
	<div>
        <div id="header-featured"> </div>
        <center>
		<canvas id="canvas" width="625" height="600"></canvas>
		<canvas id="path" width="625" height="600"></canvas>
        </center>
	</div>
	   
			<div margin = "100" align="center">
                 <input type="button" onclick = "AutoPark()" value = "Auto Parking" name="AT" style="width:100px;height:60px;">
                <input type="button" onclick = "Finish()" value = " Check" name="Finish" style="width:100px;height:60px;">    
    </div>
	<embed src="background_music..wav" autostart=true hidden=true>

</body>
</html>

```

## Report Video
https://www.youtube.com/watch?v=H2T_8ON38gM