```
#include "get_next_line.h"
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>
#include <limits.h>
#include <stdarg.h>

int	main(int argc, char** argv)
{
	int fd;
	char *file;
	void *buff;

	if (argc > 2)
		return (0);
	else
	{
		printf("Reading file %s\n\n", argv[1]);
		file = argv[1];
		fd = open(file, O_RDONLY);
		if (fd == -1)
			printf("ERROR");
		else
		{
			read(fd, buff, 10);

			printf("%s\n", (char*)buff);
		
			printf("File %s red\n", argv[1]);
		}
	}
		

	return (0);
}

```