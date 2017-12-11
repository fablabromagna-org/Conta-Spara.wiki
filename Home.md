Benvenuti nel wiki del progetto Conta&Spara.

Qui troverete informazioni riguardanti le specifiche del progetto, i riferimenti ai datasheet dei componenti HW utilizzati e le informazioni riguardanti l'architettura del sistema e l'implementazione dei singoli moduli.

# Informazioni di carattere generale

t.b.d.

# Rilevamento Energia
Il rilevamento delle informazioni energetiche è effettuato utilizzando una serie di misuratori [Eastron SDM230-Modbus](http://www.eastrongroup.com/productsview/72.html).

Informazioni di dettaglio sul protocollo e sul cablaggio dei misuratori sono disponibili alla [pagina dedicata](https://github.com/fablabromagna-org/Conta-Spara/wiki/Misuratori-SDM-230)

L'interfacciamento dei misuratori al RaspberryPI che funge da controllore avviene attraverso protocollo seriale Modbus RTU su supporto fisico RS-485.

Per la lettura dei dati modbus viene utilizzato Node-RED e il relativo modulo [node-red-contrib-modbus](https://flows.nodered.org/node/node-red-contrib-modbus)

# Dashboard e controllo

t.b.d.


# OCR Display e comando

t.b.d.