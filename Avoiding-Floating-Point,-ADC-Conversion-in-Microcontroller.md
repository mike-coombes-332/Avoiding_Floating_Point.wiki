**How to convert the ADC to a value without Floating point math.**

Let us consider a 12bit ADC, with a 3V3 reference voltage

Vout_V is the converted voltage, in volts. 
ADC_Count is the measured ADC conversion value 
ADC_Steps is the number of possible conversion values (2 rasied to the power of 12 for a 12bit ADC e.g 4096)

    double Vout_V = 0.0; 
    Vout_V = (3.3 / 4096 ) * ADC_Count; 
    Vout_V = 0.0008056640625 * ADC_Count;

[Interesting note here... a float cannot hold 3.3 / 4096 without loss of precision... a double can (on my equipment)]

We cannot eliminate floating point unless we change the scale of Vout
 parameter.
A good options would be Vout_mV or Vout_uV

[AT THIS POINT WE NEED TO UNDERSTAND OUR REQUIREMENT, ACCURACY + ERROR BUDGET etc....]

Let us say, that 1mV resolution is adequate for our application.

    uint32_t Vout_mV = 0;
    Vout_mV = (ADC_Count * 825) >> 10;     Remembering >>10 = / 1024

                                      uint32_t toDevide1 = 131072;
                                      uint32_t toDevide2 = 131072;
                                      printf("%d   %d \n\n",(toDevide1/1024),(toDevide2>>10));

                                      Output = 128   128 
So the calculation, we now have for Vout_mV has a multiplication and binary shift (bit shift division)

    uint32_t Vout_mV = 0;
    uint32_t ADC_Count = 2048;
    Vout_mV = (ADC_Count * 825) >> 10;
    printf("%d   \n",Vout_mV); // Note using printf on PC to show the result.

What do we expect the output to be? 
Well ADC_Count is half way between max and min, and so with vref = 3300mV, I would expect the value to be half that...

    1650

_**So now we have a method of calculating the VOUT voltage to mV resolution without using Floating point. **_
_**Using a multiplication and binary shift.**_


***

So how did I choose those values (* 825) and (÷ 1024)  **????**

Multiplier = (VREF_mv << x ) >> adc_bits; (3300 << 10 )>> 12

But you need to check accuracy and overflow



