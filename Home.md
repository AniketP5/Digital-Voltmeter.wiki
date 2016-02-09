* ### Digital Voltmeter

***

In this project we have made a 0-12V digital voltmeter with the help of AVR Microcontroller ATMega32 and printed the voltage on a 16X2 LCD. 

As we have to display the voltage which is in the range of 0-12 V so the main problem is that microcontroller can not handle a voltage greater than 5 V. So to solve this problem the voltage divider circuit is used so the it reduces the 12 V into around 4V (slightly less than 5 V so to ensure protection). As there is some voltage changes in the main supply the reduced voltage also changes accordingly. For voltage divider we have select that resistors from which sufficient amount of current also flows through it . At end we have come up with applying three resistors of 220 ohms. 

The Analog to Digital Converter(ADC) property of microcontroller is used to measure the voltage across a terminal.The ADC is connected to an 8-channel Analog Multiplexer which allows 8 single-ended voltage inputs constructed from the pins of PORT A.

The ADC converts an analog input voltage to a 10-bit digital value through successive approximation. The minimum value represents GND and the maximum value represents the voltage on the Aref pin minus 1 LSB. Optionally, Avcc or an internal 2.56V reference voltage may be connected to the Aref pin by writing to the REFSn bits in the ADMUX Register. The exact formula for conversion is :
              ADC=(Vin*1024) /Vref

The ADC is enabled by setting the ADC Enable bit, ADEN in ADCSRA. Voltage reference and input channel selections will not go into effect until ADEN is set. 

After the conversation is completed by the microcontroller an internal interrupt is triggered. For that ISR vector is called with the vector name ADC_vect. Any thing that has to be done when the conversion is completed is written in the ISR vector. At the end of the vector again a new conversion has to be started for ADC to compute the voltage continuously. In this project sending the voltage on the ADC0 pin on LCD is the task.

After storing the voltage in a variable our next aim is to display it to LCD. In this project we have use a 16X2 LCD I.e. it can prints 16 characters in a row and there are 2 such rows in it.

For operating the LCD it has 3 command pins and 8 data pins to send commands and data.
The command pins are named as RS,RW and Enable. The functions of the pin are:
1. RS(Register Select)
     0:Sets the LCD in Command Mode
     1: Sets the LCD in Write Mode 
2. RW(Read/Write)
     0:Sets the LCD in Write Mode
     1: Sets the LCD in Read Mode 
3. Enable 
      This pin has to be high for giving the instructions to LCD and then has to be low for LCD to be execute the instructions.

 For LCD to work in proper manner the LCD has to be initialised by sending some commands in proper order. Only after initializing any command or data can be send. LCD can print any character that are present in ASCII code. As LCD cannot print directly a variables value so the value of variable has to firstly converted into a string by using itoa ( for converting integer into string ) or dtosrf ( for converting doulble into string ) functions which are included in stdlib.h header file.

So after getting the 10 bit result the applied voltage is computed according to the function. After storing the value of voltage in a double variable the dtosrf function is applied to it and stored in a string and send to the LCD for display of it.


The ADC generates a 10-bit result which is presented in the ADC Data Registers, ADCH and ADCL. By default, the result is presented right adjusted, but can optionally be presented left adjusted by setting the ADLAR bit in ADMUX.The ten bit value is firstly stored in a single variable by using the following expression:
               TenBitValue = ADCH<<8|ADCL
