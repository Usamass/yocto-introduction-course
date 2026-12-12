CC := $(CROSS_COMPILE)gcc
CFLAGS := -Wall -Wextra -O2

TARGET := hello
LIB := libmessage.so

all: $(TARGET) $(LIB)

message.o: message.c message.h
	$(CC) $(CFLAGS) -fPIC -c $< -o $@

$(LIB): message.o
	$(CC) -shared $< -o $@

main.o: main.c message.h
	$(CC) $(CFLAGS) -c $< -o $@

# Link application against libmessage.so with $ORIGIN rpath
$(TARGET): main.o $(LIB)
	$(CC) $< -L. -lmessage -Wl,-rpath,'$$ORIGIN' -o $@

clean:
	rm -f $(TARGET) $(LIB) *.o

.PHONY: all clean
