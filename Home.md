This fork of nvtop is modified to provide more information for anyone mining with nVidia cards.

Some modification includes color scheme, total power consumption for the total number of nVidia video cards and other overclocking parameters.

**Device**: shows the nVidia GPU device

**PCIe**: show PCIe information, GEN, TX, RX

**GPU**: GPU Core clock in Mhz / GPU Max Core clock in Mhz
* If the GPU Core clock is between 200 and 100 Mhz less than Max Core clock the text becomes yellow
* If the GPU Core clock is 100 Mhz less and above than Max Core clock the text becomes red

**MEM**: GPU Memory clock in Mhz / GPU Max Memory clock in Mhz
* If the GPU Memory clock is between 200 and 100 Mhz less than Max Memory clock the text becomes yellow
* If the GPU Memory clock is 100 Mhz less and above than Max Memory clock the text becomes red

**TEMP**: Temperature
* If the temperature is **10 C** degrees less that the temperature set, the temperature text color is **orange**.
* If the temperature is above the Fan **%** speed the temperature text color becomes **red**.

**FAN**: Fan % speed

**POW**: Power information
1. **Power consumption** /
2. **Power set by overclocking** / 
3. **Max power handled by card** /
4. **Total power consumption from video cards**
5. **@ Power draw % / Power percentage % set from OverClocking vs. Max default boot GPU Power**

**GPU-Util[ ]**: GPU core clock
* GPU core clock % utilization of the set Mhz

**MEM-Util[ ]**: GPU Memory clock
* GPU memory clock utilization GByte/GByte of the set Mhz