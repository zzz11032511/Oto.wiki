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


``` 