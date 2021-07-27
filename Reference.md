```basic
import [otoStandard]

define C4: 269.292
define E#4: 380.836 

channel [ch1] begin
    bpm 100
    note C4 120
    note F#4 120
    mute 80
end

sound [piano, otoSynth] begin
    attack: 4
    decay: 3
    sustain: 2
    release: 2
    delay: 1.5
end

filter [amp, otoSynth, a] begin
    out otoSynth * a
end

loop [5] begin
    play C4 50 piano
end

in "aaa.midi" -> channel[ch2]
out piano -> amp[piano, 1.02] -> SPEAKER
out ch2[piano] -> SPEAKER

``` 