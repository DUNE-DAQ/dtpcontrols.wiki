This is the recipe sent by Tony for configuring TPG via hfButler

```
source dtp-controls/env.sh

### felix device 0 ###
hfButler.py flx-0-p2-hf init ### reset and initialise ####
hfButler.py flx-0-p2-hf cr-if --on --drop-empty ### enables cr-if and empty packet suppresion ###
hfButler.py flx-0-p2-hf flowmaster --src-sel gbt --sink-sel hits ### sets data router input to GBT source and sink to hitfinder output ###
hfButler.py flx-0-p2-hf link hitfinder -t 20 ### hitfinder threshold to 20 ###
hfButler.py flx-0-p2-hf link mask enable -c 1-63 ### this setting masks all but one wire per pipeline ###
hfButler.py flx-0-p2-hf link config --dr-on --dpr-mux passthrough --drop-empty ### enable data router ###
```