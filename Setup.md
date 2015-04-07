
Below the instructions for setting up Accurator on a mac or linux machine.

## Setup webserver ##


Install latest SWI-Prolog development release: http://www.swi-prolog.org/download/devel

Clone the Cliopatria webserver code in a suitable directory:
```bash
$ cd git
$ git clone git@github.com:ClioPatria/ClioPatria.git
```

Create a folder for the accurator server:
```bash
$ cd ..
$ mkdir accurator
$ cd accurator
```

Now configure this directory as a ClioPatria project by running:
```bash
$ ../git/ClioPatria/configure
```

You can now run the web server using the command below (typing 'halt.' will stop it):
```bash
$ ./run.pl
```
   
## Setup accurator package ##

Start the webserver and install the required cpacks:
```bash
$ ./run.pl
?- cpack_install(accurator).
```

Congratulations! If everything went well you now have a server with accurator functionallity running at: localhost:3020/intro.html

Go to Collection data to learn how to load data on the server.
