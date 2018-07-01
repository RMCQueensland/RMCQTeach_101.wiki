This sketch is designed to teach Arduino basics. It incorporates
      - An Arduino device (in my case Pro Mini),
      - A breadboard, some jumper wires,
      - A sensor (momentary button),
      - An LED,
      - A feedback switch (micro switch),
      - Some resistors (470R), and
      - A servo.
    
    This is the full program in its end state. During the class, the components are built up to show the differing aspects as the components are added to the circuit and the program written.
    
    Stage 1 - Light an LED using the blink program
    - Add the LED to the positive rail of the breadboard,
    - Add a resistor from the other LED lead to the output Arduino pin D10,
    - Write S1 code to make the LED blink, upload and test.
    
    Stage 2 - Add a pushbutton and lite the LED when the button is pressed
    - Retain the LED cct as is,
    - Add a push button to the cct with one side grounded and the other side connected to Arduino pin D9
    - Write S2 code to make the LED on when the button is pressed
    
    Stage 3 - Add a servo that toggle position with a button press
    - Retain the LED and push button cct as is,
    - add a SG90 servo, make the following connection:
      - +5V to power wire of the Servo,
      - GND to Common wire of the servo (usualiy the centre one), and
      - Arduino Pin D11 to the Control wire of the servo.
    - Write the S3 code to make the servo move
    
    Stage 4 - Add a slow movement of the servo to the program
    - Retain the LED, push button and the servo cct as is,
    - Write the S4 code to add slow motion to the servo when it changes
    
    Stage 5 - Add the servo position feedback to control the LED
     - Retain the LED, push button and the servo cct as is,
     - Add the micro switch on the servo mount assembly to the cct by:
      - NC (norm closed) leg to +5 rail,
      - NO (norm open) leg to GND, and
      - Common to Arduino Pin D8.
    Write the S5 code to the switch feedback and control the LED


