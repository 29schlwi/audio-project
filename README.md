<!DOCTYPE html>
<html>
    <head>
         <!-- Audio element -->
    <audio id="bg-music" loop>
      <source src="INSERT SOURCE PATH" type="audio/mpeg">
      Your browser does not support the audio element.
    </audio>

    <!-- UI elements -->
    <button id="start-button">Start Experience</button>
    <div id="countdown">3</div>

        <script src="https://aframe.io/releases/1.7.0/aframe.min.js"></script>
     <meta charset="utf-8">
  <title>A-Frame with Countdown and Background Music</title>
  <meta name="viewport" content="width=device-width, initial-scale=1">

<style>
      body { margin: 0; overflow: hidden; }

      #start-button {
        position: absolute;
        top: 50%;
        left: 50%;
        transform: translate(-50%, -50%);
        padding: 1em 2em;
        font-size: 1.5em;
        background: #222;
        color: white;
        border: none;
        cursor: pointer;
        z-index: 10;
      }

      #countdown {
        position: absolute;
        top: 50%;
        left: 50%;
        transform: translate(-50%, -50%);
        font-size: 8em;
        font-weight: bold;
        color: white;
        display: none;
        z-index: 9;
        text-shadow: 4px 4px 10px rgba(0,0,0,0.7);
      }
    </style>

    </head>
    <body>
        
      
  
      <a-scene>
      
      
      <a-plane 
      position="0 0 -4" 
      rotation="-90 0 0" 
      width="1000" 
      height="1000" 
      color="#7BC8A4"></a-plane>
      <a-cone 
      
      color="blue" 
      radius-bottom="1" 
      radius-top="0" 
      height="1" 
      position="3 1 -10"
      
   animation="
             
                  
          property: scale;
            from: 0 2  -6;
            to: 0 0 0;
            startEvents:click;"
            
            "
      
      
      
      
      animation__2="
      property:position;
      from:-3 0  -10; 
      to:-3 5 -10;
     easing=:easeInOutBack;
      loop:true;
      dir: alternate;
     dur: 3000;"
>
      </a-cone>
      
      <a-box
      position="0 0 -20"
      
     width="2"
     height="6"
     color="#e660b5"
     
     animation=" 
       property: rotation;
                from: 0 0 0;
                to: 0 360 0;
                dur: 1000;
                easing: linear;
                loop: true;
                
                "
          
          
          animation__2="
          property: scale;
            from: 0 2  -6;
            to: 0 0 0;
            startEvents:click;"
          
          
          "
       ></a-box>
        
        
        <a-sphere
        
         position="0 2 -6"
       radius="3.5"
          color="gray"
            
            animation__2=" 
            property: scale;
            from: 0 2  -6;
            to: 0 0 0;
            startEvents:click;"
           
      
        ></a-sphere>
          
        
        <a-torus
        color="#43A367" 
        arc="360" 
        radius="5" 
        radius-tubular="1" 
        position="0 2 -4"
        
        animation="
          property: scale;
            from: 0 2  -6;
            to: 0 0 0;
            startEvents:click;"
        ></a-torus>
        
        
        
        <a-sphere
         position="0 7 -15" 
         radius="2" 
         color="red"   
            
            
         animation="
         property:position;
         from: 0 7 -15;
         to: 6 5 -16
         easing=:easeInOutBack;
      loop:true;
      dir: alternate;
     dur: 700;"
    animation__2="
          property: scale;
            from: 0 2  -6;
            to: 0 0 0;
            startEvents:click;"
          
            
            
        ></a-sphere>
          
        <a-sphere
         position="-4 7 -15" 
         radius="2" 
         color="purple"   
         
         animation="
         property:position;
         from: -5 7 -15;
         to: 0 7 -15
         easing=:easeInOutBack;
      loop:true;
      dir: alternate;
     dur: 800;"
         
         
         "
                   animation="
          property: scale;
            from: 0 2  -6;
            to: 0 0 0;
            startEvents:click;"
                      animation__2="
          property: scale;
            from: 0 2  -6;
            to: 0 0 0;
            startEvents:click;"
         
         ></a-sphere>
        <a-box
          position="4 0 -10"
      
     width="2"
     height="2"
     color="orange"
       animation="
       property:position;
         from: 4 0 -10;
         to: 0 0 -25
         easing=:easeInOutBack;
      loop:true;
      dir: alternate;
     dur: 800;"
       
       
       
       "
       
                 animation__2="
          property: scale;
            from: 0 2  -6;
            to: 0 0 0;
            startEvents:click;"
       
       
        ></a-box>
        
        <a-sky color="#2bace3"></a-sky>
         <a-camera>
                <a-cursor></a-cursor>
            </a-camera>
        </a-scene>
   
    </body>
</html>
