Adds or removes signed FECs
- `-a XXXXXXXX ...`: add FEC(s)
- `-r XXXXXXXX ...`: remove FEC(s)
- `-rf XXXXXXXX ...`: force remove FEC(s) (removes FECs that were originally on vehicle)
- `-f [file]`: .fecs file to modify

Example (add Apple CarPlay and Android Auto if they do not exist): `fecswap -a 00060800 00060900 -f /mnt/persist_new/fec/granted.fecs`