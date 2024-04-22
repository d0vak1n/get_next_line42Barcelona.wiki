```
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>
#include <limits.h>
#include <stdarg.h>
#include <stdlib.h>
#include "get_next_line.h"

int	main(int argc, char** argv)
{
	int fd;
	char *file;
	char *string;

	if (argc > 2)
		return (0);
	else
	{
		printf("Reading file %s\n\n", argv[1]);
		file = argv[1];
		fd = open(file, O_RDONLY);
		if (fd == -1)
			printf("FILE ERROR");
		else
		{	
			while (1)
			{
				string = get_next_line(fd);
				if(!string)
					break ;
				printf("%s", string);
				printf("|");
				free(string);
			}
		}
	}
	return (0);
}
```