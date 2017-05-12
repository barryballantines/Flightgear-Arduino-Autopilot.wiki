# Hardware: Layout for the 7-segment display with shift register

[[https://github.com/barryballantines/Flightgear-Arduino-Autopilot/blob/master/documentation/7-segment-shift-register-layout.png|alt=7-segment shift-register layout]]

The implementation for driving digits to the shift register depends highly on the mapping of the output pins of the shift register `Q0, Q1, ..., Q7` to the segments of the LED display `a, b, c, ... g, DP`. 

For my implementation I decided to use a straight forward mapping: `Q0 -> a, Q1 -> b, ..., Q6 -> g`, and finally `Q7 -> DP`. 

With 8 segments of the LED display, the data which needs to be send to the shift register for displaying a single digit fits perfectly into one byte. The bit order of this byte is actually what is determined by the pin-to-pin mapping of the LED display and the shift register:

If we want to display the decimal point, we need to have a `HIGH` state on the output pin `Q7` of our shift register (after the latch pin has been activated). `Q7` is the last output pin of the register, so the bit for the decimal point needs to be send first. If we write the data byte with the least significant bit first (LSBFIRST) method, the data byte will look be `B00000001`. For the digit `1` we have to activate segment `b` and `c`, therefore the byte will be `B01100000` and so on.

Here is the code for rendering all digits and also SPACE, `-` and `.`:

    // segment byte order: a b c d e f g DP
    const byte DIGIT_TO_BYTES[] = {
        B11111100, // 0
        B01100000, // 1
        B11011010, // 2
        B11110010, // 3
        B01100110, // 4
        B10110110, // 5
        B10111110, // 6
        B11100000, // 7
        B11111110, // 8
        B11110110, // 9
        B00000000, // SPACE
        B00000010, // -
        B00000001, // .
    };

    byte digitToByte(int digit) {
       if (digit>=0 && digit<13) {
           return DIGIT_TO_BYTES[digit];
       } else {
           return B00000000;
       }
    }

    // write digit to shift register...
    void writeDigit(int digit) {
        // set pin state for clock, latch and data to LOW
        digitalWrite(_clockPin, LOW);
        digitalWrite(_latchPin, LOW);
        digitalWrite(_dataPin, LOW);

        // shiftOut digit.
        byte segments = digitToByte[i];
        shiftOut(_headingDisplayDataPin, _clockPin, LSBFIRST, segments);

        // activate output pins...
        digitalWrite(_latchPin, HIGH);
    }

    // write the digits 0, ..., 9, ' ', '-' , '.' to the display and wait for 1 second
    void testDisplay() {
        for (int i=0; i<13; i++) {
            writeDigit(i)
            delay(1000);
    }


 


