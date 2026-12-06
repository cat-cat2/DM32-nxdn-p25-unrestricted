# DM32 Progress

I have found in testing with [SDRTrunk](https://github.com/dsheirer/sdrtrunk) on DM32 doing 918mhz I could see a clear rf signal as a red line but no audio on FM (I did not test any other protocols). On 740mhz (FD6818 has been tested to be good on 740mhz) I was unable to test because of a stronger signal. The reason I think I was able to see clear rf signal on [SDRTrunk](https://github.com/dsheirer/sdrtrunk) for 918mhz I'm pretty sure my DM32 has FD6818B (newer version of FD6818) but I don't know for sure I could be wrong.

# DM32 Update Progress

## 1.0.0v 12/4/2026 bug fixes 
I fixed bug were you could only go up to 740mhz, so I made it go up to 1300mhz.

## 1.0.0v 12/4/2026 Allowed Transmitting on non ham bands 
I have done this because you can receive on non ham bands on [DM32-nxdn-p25](https://github.com/donttellmeimcute/DM32-nxdn-p25) but I also wanted to transmit on non ham bands and I assumed that others wanted todo the same so I made this repo.
