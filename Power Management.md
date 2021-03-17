# Power Management

![wemos-d1-mini-schematic](media/wemos-d1-mini-schematic.jpg)

## Approximate Power Specifications

Maximum 'On' Time : 24H
Maximum Standby Time : 1 Week
Current Battery Capacity : 700mAh

Current Power Usage, no optimization : 50mA
Current Time On No Optimization : ~14H

Deep Sleep Current : TBD

ESP8266 Logic Level : 3.3v
Voltage Sense Max Voltage: 4.2V ( Lipo battery , will need divider )

## Power Saving Strategies

Items are listed in approximately highest to lowest in power savings per list.

### ESP8266 Adjustments

- Use Deep Sleep as often as possible with wakeup interrupt on rising edge of MPU6050.
  - This can be used when the unit is not currently using a function and has not been touched in n seconds.
- Disable WIFI/Bluetooth/Any other unnecessary chip features
- Use lighter sleep modes when applicable.
  - May be able to keep the timers running while lowering clock speed/light sleeping
- Lower clock speeds if tolerance allows

### MPU6050 Strategies

- Use the MP6050 in the lowest power configuration possible
- Disable the ALU that handles PID/Math if not needed

### LCD Adjustments Based on Use Cases

- Turn off non-visible/bottom LCD
- All LCD's that are not the current function LCD can be dimmed.
- Dim LCDs after a time until touched, except the primary LCD
- Turn off all LCDs when no active timer and no active touch

### General

- Poll as infrequently as possible and be reactive with interrupts
- Avoid serial/debug junk in release