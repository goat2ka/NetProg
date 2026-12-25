# Makefile для клиента echo (TCP)

CC      = gcc
CFLAGS  = -Wall -Wextra -Wpedantic -O2 -std=c11 -D_POSIX_C_SOURCE=200112L
TARGET  = echo_client
SRC     = echo_client.cpp
OBJ     = $(TARGET).o

.PHONY: all clean

all: $(TARGET)

$(TARGET): $(OBJ)
	$(CC) $(CFLAGS) -o $@ $^

$(OBJ): $(SRC)
	$(CC) $(CFLAGS) -x c -c -o $@ $<

clean:
	rm -f $(TARGET) $(OBJ)
