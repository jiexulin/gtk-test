CFLAGS += `pkg-config --cflags gtk+-3.0`
LIBS = `pkg-config --libs gtk+-3.0`

TARGET = example-1

all: ${TARGET}

${TARGET}: ${TARGET}.o
	${CC} ${CFLAGS} -o $@ $< ${LIBS}

%.o: %.c
	${CC} ${CFLAGS} -c -o $@ $^

clean:
	rm -rf *.o ${TARGET}
