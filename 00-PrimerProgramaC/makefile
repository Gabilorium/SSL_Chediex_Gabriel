
compilador.o: main.o source.o
	gcc main.o source.o -o compilador.o

main.o: main.c source.h
	gcc -c main.c

source.o: source.c 
	gcc -c source.c