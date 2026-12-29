# 2027-vektory


# Žurnal

## 2026-12-29

Email Pepík:  soubory Zaklad.zip a Data.zip 

Data.zip obsahuji dve ulohy Male_okoli a Vektory_18_H_b spocitane pro
nultou a prvni iteraci.
 
### Zaklad.zip

Obsahuje seznam cisel "free" bodu a souboru Vektory_17_00.xml, kde
neni uvedena sekce free bodu

# Binarky gama-g3 a gama-g3-iter
	cd 2027-vektory
	git clone git://git.sv.gnu.org/gama.git
	./autogen.sh
	./configure	
	make
	
## Symlinks
	sudo gnome-terminal
	cd /usr/local/bin
	ln -s  /home/cepek/2027-vektory/gama/src/gama-g3
	ln -s  /home/cepek/2027-vektory/gama/src/gama-g3-iter


