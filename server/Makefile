CC ?= gcc
CFLAGS = -Iinclude -lpthread -Wall -Werror
SRC = aesdsocket.c
OBJECTS=$(wildcard *.o)
TARGET = aesdsocket
ifeq ($(CHAR_DRIVER), 0) 
DEFS := -DUSE_AESD_SOCKET_DEVICE=$(CHAR_DRIVER)
endif

CROSS_COMPILE: $(SRC)
	$(CROSS_COMPILE)$(CC) -o $(TARGET) $(CFLAGS) $(SRC) $(LDFLAGS) $(DEFS)
default:
	$(CC) -o $(TARGET) $(SRC) $(CFLAGS) $(DEFS)
clean:
	rm -f $(TARGET) $(OBJECTS) 
