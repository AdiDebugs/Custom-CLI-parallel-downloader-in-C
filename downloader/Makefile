CC = gcc

CFLAGS = -std=gnu11 -Wall -Wextra -Wpedantic -Wshadow -Wformat=2 -g -pthread
LDLIBS = -lssl -lcrypto -pthread

SRC = main.c parser.c connections.c tls.c optimal_threadc.c multithreading.c

HEADERS = parser.h impheads.h tls.h connections.h optimal_threadc.h multithreading.h

downloader: $(SRC) $(HEADERS)
	$(CC) $(CFLAGS) $(SRC) -o $@ $(LDLIBS)