# Setup Informations

### Is your Waterfall looking low quality and you want higher quality?
**Change this value to a higher number:**
```waterfall_size=2048```
**The higher the more quality the waterfall will have, but the more network/resources it will consume.**


### Is your Waterfall to low fps / running to slow?
**Change this value to a higher number:**
```fft_size=131072```
**The higher the faster the waterfall will run until its at the max FPS. I recommend doubling it and not doing it in weird steps, multiply by 2 or 4 etc.**

### Do you wanna save a bit of bandwidth?
**Change this value to a lower number:**
```audio_sps=48000```
**The lower this number is the less samplerate the users can choose, meaning you cant listen wider than this. For HF you can go down to 15000 or 12000 as most signals are not that wide.**

### What is fft_threads?
**FFT Threads is the number of threads it uses of your CPU to convert time domain into frequency domain**
```fft_threads=4```
**The higher this number the more Cores of your CPU it uses, set it to a good value depending on your CPU.**

### Is the S Meter showing too high values?
**SMeter Offset is the offset of the SMeter, set it to a minus value to reduce the smeter value otherwise to a higher value to higher it.**
```smeter_offset=0```
**The higher this number the higher the SMeter will show.**

### How to add markers?
To add markers add a file in the backend that is called markers.json in the same folder as the config.toml and put in content like this (starting from Version 1.5.0):
```json
{
  "markers": [
    {
      "frequency": 7100000,
      "name": "40m Band",
      "mode": "LSB"
    },
    {
      "frequency": 14200000,
      "name": "20m Band",
      "mode": "USB"
    },
    {
      "frequency": 28400000,
      "name": "10m Band",
      "mode": "USB"
    },
    {
      "frequency": 100300000,
      "name": "Radio",
      "mode": "FM"
    }
  ]
}
```
