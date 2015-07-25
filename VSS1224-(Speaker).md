```
NE_VSS1224 v1.0

                                     \ |  ___ 
                                   |\ \|  ___  
                                   | \

                                 NYA ELEKTRISKA
                             innovation information

DCPU-16 Hardware Info:
    Name: VSS1224 - Variable Sound Speaker
    ID: 0x02060001, version: 0x1224
    Manufacturer: 0x1c6c8b36  (NYA_ELEKTRISKA)


Description:
    The VSS1224 is a speaker compatible with the DCPU-16.
    It can generate beeps at a fixed amplitude, on a range varying from 50
    Hz to 1600 Hz.
    It has two distinct channels, the second one being slightly quieter.

Interrupt Behavior:
    When a HWI is received by the VSS1224, it reads the A register and
    does one of the following actions:
    
    0: If B is nonzero, sets the frequency of the first channel of the
       speaker to B Hz (clamped to 50-1600 Hz).
       If B is zero, the speaker will stop generating beeps.
    1: If B is nonzero, sets the frequency of the second channel of the
       speaker to B Hz (clamped to 50-1600 Hz).
       If B is zero, the speaker will stop generating beeps.
```