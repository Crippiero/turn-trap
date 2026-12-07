# PCB - striscia singola (strip) Turn&Trap

Stato: libreria sensore pronta e verificata. Schema e layout della striscia ancora da fare.

## Sensore AH3505 (AH49E), pacchetto SOT-23-3L
Fonte: scheda tecnica serie AH35, Nanjing AH Electronics (copia in ../docs/AH35-series-datasheet.pdf).
- Pinout: 1 = VCC, 2 = GND, 3 = VO (uscita analogica)
- Alimentazione: 4.5 V - 6.0 V (max assoluto 8.0 V), Icc max 12 mA
- Uscita a riposo (B=0, 5 V, 25 C): 2.30 / 2.50 / 2.70 V
- Sensibilita': 12.5 / 17.0 / 20.5 mV/mT, campo lineare +-90 mT
- Temperatura: -40 C ... 125 C

## Libreria
- lib/turn-trap.kicad_sym: simbolo AH3505 (pin 1 VCC, pin 2 GND, pin 3 VO)
- lib/turn-trap.pretty/SOT-23-3L_AH3505.kicad_mod: footprint con pad 1 VCC, 2 GND, 3 VO (ordine del datasheet)
- sym-lib-table, fp-lib-table: librerie di progetto (KIPRJMOD)

## Perche' il footprint vecchio non andava
Nella netlist di produzione della cella (../casella/production/netlist.ipc) i tre pad del sensore erano:
pad 1 = GND, pad 2 = segnale, pad 3 = VCC.
Il datasheet dice invece 1 = VCC, 2 = GND, 3 = VO. GND e VCC erano scambiati, il segnale era sul pad sbagliato: per inserire il sensore i piedini andavano piegati a mano.
Il footprint nuovo segue solo il datasheet.

Verifica: il sensore fisico va provato con il multimetro in continuita' (quale piedino e' VCC, quale GND) prima di ordinare la PCB.

## Prossimi passi
1. Schema di una striscia: 11 sensori AH3505 + 11 LED WS2812B (22 con i due LED per cella) + CD74HC4067SM (mux a 16 canali), bus COM condiviso.
2. Decidere: sensore AH3505 (analogico, come scelto) con ADC, oppure A1104 digitale come alternativa.
3. Layout di una striscia (1 x 11 celle) e backplane.

## Nota
La versione precedente del lavoro (cartella fuori dal repository) e' in /Volumes/SanDiskFile/files/Project/robotica2026/kicad/turn-trap-strip/.
