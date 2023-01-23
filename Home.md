Welcome to the Avoiding_Floating_Point wiki!


Test Case

Raspberry Pi Pico (RP2040 microcontroller) 
125MHz CPU Core Frequency

Internal Temperature Sensor Reading

* 1. FLOATING POINT Time Delta for 10000 calls of function = 60887uS, Time per function call = 6.088700uS 
* 1. INTEGER        Time Delta for 10000 calls of function = 28781uS, Time per function call = 2.878100uS 

Going from 6.088uS to 2.878 = Significant improvement.

In terms of CPU CLKs (80nS) this equates to...
Going from ~76CLKs to ~36 CLKs  

Floating Point Function
`float read_onboard_temperature(const char unit) {
    
    /* 12-bit conversion, assume max value == ADC_VREF == 3.3 V */
    const float conversionFactor = 3.3f / (1 << 12);

    float adc = (float)adc_read() * conversionFactor;
    float tempC = 27.0f - (adc - 0.706f) / 0.001721f;

    if (unit == 'C') {
        return tempC;
    } else if (unit == 'F') {
        return tempC * 9 / 5 + 32;
    }

    return -1.0f;
}`

Integer (mC) Function
`int read_onboard_temperatureI(void)
{
    int ADCread = adc_read();
    ADCread*=-121059;
    ADCread=ADCread>>8;
    ADCread+=441206;
    return ADCread;
}`



