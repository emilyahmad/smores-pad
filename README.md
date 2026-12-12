# S'mores Pad
A s'mores themed macropad with 4 keys and a 0.91" OLED, powered by a XIAO ESP32-C3. The marshmallow keycaps (took apart from those popular toasted bread fidget keychains) and chocolate and graham-cracker inspired 3D printed case (currently black - hoping to color soon) make it a super cute accessory for fall. The XIAO's built-in USB-C is exposed on the side of the board for power and data  <img src="https://raw.githubusercontent.com/emilyahmad/smores-pad/main/images/smores-emoji.png" alt="s'mores" height="20" align="top">

<p align="center">
  <img src="https://raw.githubusercontent.com/emilyahmad/smores-pad/main/images/printed-case.jpeg" alt="Finished S'mores Pad" height="320">
  <br>
  <sub><a href="https://youtube.com/shorts/Tp6h0N3CoMg">Watch the video demo</a></sub>
</p>

### Hardware
<table>
  <tr>
    <th>Schematic</th>
    <th>PCB</th>
    <th>Final Product</th>
  </tr>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/emilyahmad/smores-pad/main/images/schematic4.png" alt="Schematic" width="263"></td>
    <td align="center"><img src="https://raw.githubusercontent.com/emilyahmad/smores-pad/main/images/final_pcb.png" alt="PCB" width="195"></td>
    <td align="center"><img src="https://raw.githubusercontent.com/emilyahmad/smores-pad/main/images/macropad-final-product.png" alt="Finished S'mores Pad" width="135"></td>
  </tr>
</table>

<p align="center">
  <img src="https://raw.githubusercontent.com/emilyahmad/smores-pad/main/images/soldering-readme.png" alt="Soldering in progress" height="320"><br>
  <sub>Board size: 45.87 x 57.85 mm</sub>
</p>

### BOM

| Item    | Purpose                                 | Quantity | Source                                                                                                 |
| ------- | --------------------------------------- | -------- | ------------------------------------------------------------------------------------------------------ |
| U1      | XIAO ESP32-C3 (MCU)                     | 1        | Seeed Studio                                                                                           |
| OLED    | 0.91" 128x32 I2C OLED (SSD1306)         | 1        | [Amazon](https://www.amazon.com/gp/product/B07PDFCVXL/ref=ox_sc_act_image_1?smid=A2ZDGCOOU4F0SF&psc=1) |
| R1, R2  | 5.1K I2C pull-ups (THT)                 | 2        | Arduino starter kit                                                                                    |
| SW1-SW4 | Cherry MX switches                      | 4        | Amazon                                                                                                 |
| Keycaps | Marshmallow keycaps                     | 4        | [Amazon](https://www.amazon.com/gp/product/B0GXKFVZB1/ref=ox_sc_act_title_2?smid=A2N8YDAE199BID&psc=1) |
| PCB     | Mounting and wiring                     | 1        | JLCPCB                                                                                                 |