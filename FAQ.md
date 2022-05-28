Frequently Asked Questions & Answers

Q: How do I get started what do I need?

A: An RF capture device with enough bandwith such as an CX Card or DdD if you have acsess to 14-20mhz constant sample output Ossiliscopes that also works

The oboviuse VCR / Tapes / 1GB for every min of expected capture time of free space.

Q: Is this the best way to preserve analogue media?

A: While keeping originals is always recommended, the RF capture process involves captureing an exact copy of the **orignal signal content** now you need one capture device per signal so while its simple you may depending on investment of setup, need to do multible captures for example VHS with HIFI video is one signal output and the HIFI audio is anouther, this is less of an issue for one signal formats like Video8/HI8 ware there is one signal RF signal point of capture containing all information.

Q: Why is this so much better than a 10k conventional setup?

A: It costs under 60USD or under 500USD depending on your level of setup you wish to invest in and or how much exsisting equipment you own however the final ‘’visual’’ quality is up to how you decide to handle and master it, if you can get an decent RF capture out of your deck then it works, the process cuts out the costs of aging and infalted dedicated hardware in exchange for finer control and archvial capture.

Q: Is RF capture like normal video capture?

A: No it's a little more advanced & simple, as your copying the whole signal as its playing there is less worrys if there is tape shedding or handling damage

as its not a video file your not stuck with an fixed quality level or fixed processing just the potential of the media format its self and magnetic condition.

Once you have made an capture setup and your workflow is in order its as simple as connect to signal, run command capture signal, run command decode signal, run command export video, simple as copy paste edit command per tape.

Q: Is VHS-Decode better than a Time Base Corrector in an AG-1980P for example?

A: It does everything broadcast TBCs can do and more down to frame or even RF sample-level control as its non-real-time after the fact processing every single frame could be decoded differently if desired the best example of this is the --recheck_phase command witch on each frame makes sure the colour is correctly processed in simple terms with a small hit to processing speed.

Q: Do I need a normal capture card or a conventional setup at all?

A: Essentially you dont even need a monitor for your VCR, with just an CX card can give you a full-frame live output of the composite signal, but practically if you can get your hands on a Sony PVM (or JVC's) it will make your life easyer to check for VBI data and alienment and tape stablity and servicing ease.

Q: I have issues with RF captures with my normal capture hardware and monitor connected?

A: Its pulling too much signal, either add an capacitor 10uf to 100uf 16v in-line with your RF tap point is common practice or just disconnect all but the RF capture hardware.

Q: I have hard white lines in my decodes what are these?

A: Loss of tracking but more common lack of signal data in samples you may need to check your grounding or add a capacitor and or adjust your VCR's tracking head cleaning is advised as well.

Q: What about VITC Timecode and Subtitles/Teletext data?

A: If the signal portion is intact and or correctly recorded, VBI area data is  100% recoverable as decoding outputs the full 1135x625 PAL & 910x525 NTSC frame to work with any standard tools or FFMPEG can handle it (however ld-process-vbi will cover all of this in coming updates) [wiki information on this.](https://github.com/oyvindln/vhs-decode/wiki/VITC-&-Subtitles)

Q: Why does decode only run at 2-3fps on X86 hardware and 5-7fps on an M1 Max

A: CPU Speed & Cache are the main bias in terms of compute to processing speed this means today the more intergrated systems like the M1 Max cost a lot but  but the software is no where near-complete nor extremely optimised however this does not stop you from running multible decodes and seprate points on high core systems for the small extra post handling trade off.

Q: Why is my expensive JVC Prosumer Deck so low SNR?

A: This is an intesting thing that needs more per model documentation JVC decks genarlly seem to have weaker RF output compared to Panasonic/Samsung decks.
