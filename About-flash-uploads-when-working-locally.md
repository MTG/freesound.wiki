It has been observed that the flash upload can be problematic when working locally on ubuntu.

If you run the django server as localhost or 127.0.0.1, it seems as though flash cannot resolve this host properly when appending it to the relative url: /home/upload/file.
This results in an IOError.

If you instead run django with the ip address of your local computer the problem is resolved.
