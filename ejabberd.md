## Build

```bash
$ git clone https://github.com/processone/ejabberd.git
$ cd ejabberd && ./autogen.sh
$ ./configure --enable-mysql --enable-pgsql --enable-riak --enable-sqlite --enable-elixir --enable-tools
$ make -j3
$ make test
```