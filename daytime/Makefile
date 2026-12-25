# Makefile для клиента daytime (UDP)

CC      = gcc
CFLAGS  = -Wall -Wextra -Wpedantic -O2 -std=c11 -D_POSIX_C_SOURCE=200112L -D_DEFAULT_SOURCE
TARGET  = daytime_client
SRC     = daytime_client.cpp
OBJ     = $(TARGET).o

.PHONY: all clean

all: $(TARGET)

$(TARGET): $(OBJ)
	$(CC) $(CFLAGS) -o $@ $^

$(OBJ): $(SRC)
	$(CC) $(CFLAGS) -x c -c -o $@ $<

clean:
	rm -f $(TARGET) $(OBJ)
