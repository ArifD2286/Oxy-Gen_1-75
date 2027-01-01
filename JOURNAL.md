---
Title: "Oxy Gen_1 75"
github: " "
Description: "My first attempt on making my own open-source wired, hot-swappable low profile 75% keyboard, powered by a Raspberry Pi Pico."
Created_at: "2026-11-30"
---
References:
https://github.com/Aahil78/KB75
https://keeb.hackclub.com/docs/pcb-design/
https://www.melgeek.com/cdn/shop/files/O2_for_Mac_Wireless_Mechanical_Keyboard_7.jpg?v=1780458631&width=2048


### Jan 1 2027
Happy new year :D
Notes:
- The keyboard would have 83 keys in total
- The max length for each row would be 16u

- Keyboard info:
  - Layout:
    - R1: 15 keys; 13x1u + 2x1.5u = 16u           ; 1.5u, 13x1u, 1.5u
    - R2: 15 keys; 14x1u + 1x2u = 16u             ; 13x1u, 2u, 1u
    - R3: 15 keys; 13x1u + 2x1.5u = 16u           ; 1.5u, 12x1u, 1.5u, 1u
    - R4: 14 keys; 12x1u + 1x1.75u + 1x2.25u = 16u; 1.75u, 11x1u, 2.25u, 1u
    - R5: 14 keys; 12x1u + 1x1.75u + 1x2.25u = 16u; 2.25u, 10x1u, 1.75u, 2x1u
    - R6: 10 keys; 6x1u + 3x1.25u + 1x6.25u = 16u ; 3x1u, 1.25u, 6.25u (spacebar), 2x1.25u, 3x1u



### Dec 31 2026
Notes:
- In kicad, we must use the footprint specifically for the kailh choc v2 as the size of the centre hole is different from the v1 - named CPG1353. The metal pins can share the same sockets so we could use the kailh hotswap socket instead of mill max


### Dec 1 2026
I've done some research, so far here are the list of components that i will need (likely will be adding more/change in the future):
 Item                                | Qty
- Raspberry pi pico                  | 1
- Kailh choch v2 low profile switch  | 82
- Diodes                             | 82
- RGB Leds (maybe single color leds) | 82 - 84
- Capacitor                          | 82 - 84


Notes:
- A 75% keyboard has 82 switches
- The capacitors are for the rgb leds as the power could drop due to the quick switch in the colors, so the capacitors would compensate for the power drops when the leds need it
