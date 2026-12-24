

#**VARIABLES**

#*LED plot variables*

brightness_symbol = "B"  #-> shape of "B"


#*Brightness variables*

# 240:
g_240b = 0
b_240b = 0
r_240b = 0

# 230:
g_230b = 40
b_230b = 40
r_230b = 40

# 220:
g_220b = 80
b_220b = 80
r_220b = 80

# 210:
g_210b = 120
b_210b = 120
r_210b = 120

# 200:
g_200b = 160
b_200b = 160
r_200b = 160

# 190:
g_190b = 200
b_190b = 200
r_190b = 200

# 180:
g_180b = 240
b_180b = 240
r_180b = 240

# 170:
g_170b = 280
b_170b = 280
r_170b = 280

# 160:
g_160b = 320
b_160b = 320
r_160b = 320

# 150:
g_150b = 360
b_150b = 360
r_150b = 360

# 140:
g_140b = 400
b_140b = 400

r_140b = 400
# 130:
g_130b = 440
b_130b = 440
r_130b = 440

# 120:
g_120b = 480
b_120b = 480
r_120b = 480

# 110:
g_110b = 520
b_110b = 520
r_110b = 520

# 100:
g_100b = 560
b_100b = 560
r_100b = 560

# 90:
g_90b = 600
b_90b = 600
r_90b = 600

# 80:
g_80b = 640
b_80b = 640
r_80b = 640

# 70:
g_70b = 680
b_70b = 680
r_70b = 680

# 60:
g_60b = 720
b_60b = 720
r_60b = 720

# 50:
g_50b = 760
b_50b = 760
r_50b = 760

# 40:
g_40b = 800
b_40b = 800
r_40b = 800

# 30:
g_30b = 840
b_30b = 840
r_30b = 840

# 20:
g_20b = 920
b_20b = 920
r_20b = 920

# 10:
g_10b = 960
b_10b = 960
r_10b = 960

# 0:
g_0b = 1000
b_0b = 1000
r_0b = 1000



#**FUNCTIONS**
  
    
def bright_grid():
  
  basic.clear_screen()
  
  bright = input.light_level()
  
  if bright >= 250:
    led.plot(0, 0)
        

  if bright > 240:
    led.plot(0, 1)
        

  if bright > 230:
    led.plot(0, 2)
                
    
  if bright > 220:
    led.plot(0, 3)
               
    
  if bright > 210:
    led.plot(0, 4)
        

  if bright > 200:
    led.plot(1, 0)
        
    
  if bright > 190:
    led.plot(1, 1)
     
        
  if bright > 180:
    led.plot(1, 2)
       
    
  if bright > 170:
    led.plot(1, 3)
        

  if bright > 160:
    led.plot(1, 4)
        
        
  if bright > 150:
    led.plot(2, 0)
        
        
  if bright > 140:      
    led.plot(2, 1)
        
        
  if bright > 130:
    led.plot(2, 2)
    
    
  if bright > 120:
    led.plot(2, 3)
        

  if bright > 110:
    led.plot(2, 4)
        

  if bright > 100:
    led.plot(3, 0)
                
    
  if bright > 90:
    led.plot(3, 1)
               
    
  if bright > 80:
    led.plot(3, 2)
        

  if bright > 70:
    led.plot(3, 3)
        
    
  if bright > 60:
    led.plot(3, 4)
     
        
  if bright > 50:
    led.plot(4, 0)
       
    
  if bright > 40:
    led.plot(4, 1)
        

  if bright > 30:
    led.plot(4, 2)
        
        
  if bright > 20:
    led.plot(4, 3)
        
        
  if bright > 0:      
    led.plot(4, 4)
        
      
      
def bright_symbol():
  basic.clear_screen()
  basic.show_string(brightness_symbol)
  pause(500)
  basic.clear_screen()
  pause(500) 
  

def get_brightness_colour():
  bright = input.light_level()
  
  if bright >= 240:
    return g_240b, b_240b, r_240b
      

  elif bright >= 230:
    return g_230b, b_230b, r_230b
      

  elif bright >= 220:
    return g_220b, b_220b, r_220b
      
    
  elif bright >= 210:
    return g_210b, b_210b, r_210b
      
    
  elif bright >= 200:
    return g_200b, b_200b, r_200b
      
    
  elif bright >= 190:
    return g_190b, b_190b, r_190b
      
    
  elif bright >= 180:
    return g_180b, b_180b, r_180b
      
    
  elif bright >= 170:
    return g_170b, b_170b, r_170b
      
    
  elif bright >= 160:
    return g_160b, b_160b, r_160b
    

  elif bright >= 150:
    return g_150b, b_150b, r_150b
    
    
  elif bright >= 140:  
    return g_140b, b_140b, r_140b  
    

  elif bright >= 130:
    return g_130b, b_130b, r_130b

  
  elif bright >= 120:
    return g_120b, b_120b, r_120b
    
    
  elif bright >= 110:  
    return g_110b, b_110b, r_110b  
    

  elif bright >= 100:
    return g_100b, b_100b, r_100b
  
  
  elif bright >= 90:
    return g_90b, b_90b, r_90b
    
    
  elif bright >= 80:  
    return g_80b, b_80b, r_80b  
    

  elif bright >= 70:
    return g_70b, b_70b, r_70b
  
  
  elif bright >= 60:
    return g_60b, b_60b, r_60b
    
    
  elif bright >= 50:  
    return g_50b, b_50b, r_50b  
    

  elif bright >= 40:
    return g_40b, b_40b, r_40b
  
  
  elif bright >= 30:
    return g_30b, b_30b, r_30b
    
    
  elif bright >= 20:  
    return g_20b, b_20b, r_20b  
    

  elif bright >= 10:
    return g_10b, b_10b, r_10b
  
  
  else:
    return g_0b, b_0b, r_0b




def show_brightness(): 
  bright_grid()
  green, blue, red = get_brightness_colour()
  bright_led(green, blue, red)



def bright_led(green, blue, red): 				
  pins.analog_write_pin(AnalogPin.P0, green)#-> only need one functon for
  pins.analog_write_pin(AnalogPin.P1, blue)# | brightness after using parameters.
  pins.analog_write_pin(AnalogPin.P2, red)

#**BUTTONS**


# Brightness mode
brightness_mode = False

def activate_brightness_mode():
  bright_symbol()
  pause(200)
  global brightness_mode
  brightness_mode = True
    

input.on_button_pressed(Button.A, activate_brightness_mode)

# Main loop
while True:
    if brightness_mode:
        show_brightness()

    pause(200)
