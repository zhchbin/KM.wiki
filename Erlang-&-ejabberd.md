# ejabberd
### Build

```bash
$ git clone https://github.com/processone/ejabberd.git
$ cd ejabberd && ./autogen.sh
$ ./configure --enable-mysql --enable-pgsql --enable-riak --enable-sqlite --enable-elixir --enable-tools
$ make -j3
$ make test
```

### ODBC config

* /etc/ejabberd/ejabberd.yml

```yaml
default_db: odbc
odbc_database: "ejabberd"
odbc_password: "<<Password>>"
odbc_port: 3306
odbc_server: "localhost"
odbc_type: mysql
odbc_username: "ejabberd"
```

# Erlang

### Start erlang application from command line

```bash
$ erl -pa ebin -eval "application:start(myapp)" -noshell -s init stop
```
