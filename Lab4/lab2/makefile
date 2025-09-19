myProgram: main.o isOdd.o
	g++ -Wall -g -o myProgram main.o isOdd.o

main.o: main.c isOdd.h
	g++ -Wall -g -c main.c

isOdd.o: isOdd.c isOdd.h
	g++ -Wall -g -c isOdd.c

clean:
	rm -f main.o isOdd.o myProgram
