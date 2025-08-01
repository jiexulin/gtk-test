CFLAGS += `pkg-config --cflags gtk+-3.0`
LIBS = `pkg-config --libs gtk+-3.0`

all: example-0

example-0: example-0.o
	${CC} ${CFLAGS} -o $@ $< ${LIBS}

%.o: %.c
	${CC} ${CFLAGS} -c -o $@ $^

clean:
	rm -rf *.o example-0
