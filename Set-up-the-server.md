1) Requirements:

- mongodb (if you choose to use this storage)
- supervisorctl (optional)
- nginx (optional)

2) Let `<A>` be the desired working directory, run the following:

    $ go get -u github.com/asticode/go-astichat/...
    $ go build -o $GOPATH/src/github.com/asticode/go-astichat/server/server github.com/asticode/go-astichat/server
    $ mv $GOPATH/src/github.com/asticode/go-astichat/server/server <A>/server
    $ chmod +x <A>/server
    $ cp -R $GOPATH/src/github.com/asticode/go-astichat/server/resources/* <A>
    $ mkdir <A>/build-directory
    $ nano <A>/local.toml

and copy/replace the following:

    # Base
    path_static = "<A>/static"
    path_templates = "<A>/templates"

    # Addr
    [addr]
    http = "127.0.0.1:<your http port>"
    udp = ":<your udp port>"

    # Builder
    [builder]
    path_working_directory = "<A>/build-directory"
    server_addr = "<the public udp address>"

    # Mongo
    [mongo]
    addr = "<your mongo addr (127.0.0.1:27017 by default)>"

Then run:

    $ chown -R www-data: <A>

3) Test the server is set up correctly by running:

    $ sudo -u www-data <A>/server -c <A>/local.toml -v

4) (optional) Run the following command to set up the server to run with supervisorctl:

    $ nano /etc/supervisor/conf.d/go-astichat.conf

and copy the following:

    [program:go-astichat]
    command=<A>/server -c <A>/local.toml -v
    autostart=false
    autorestart=true
    startretries=10
    user=www-data
    directory=<A>
    environment=GOPATH=<your GOPATH>,GOROOT=<your GOROOT>,PATH=$GOROOT/bin:/usr/bin
    redirect_stderr=true
    stdout_logfile=/var/log/supervisor/go-astichat.log
    stdout_logfile_maxbytes=50MB
    stdout_logfile_backups=10

Then run:

    $ supervisorctl reread
    $ supervisorctl update
    $ supervisorctl start go-astichat

If the process doesn't run correctly, check out the logs at `/var/log/supervisor/go-astichat.log`

5) (optional) Run the following commands to set up an nginx reverse proxy for your HTTP server:

    $ nano /etc/nginx/sites-available/<your domain>

And copy/replace the following:

    server {
        listen 80;
        root <A>;
        index index.html;

        server_name <your domain>;

        location /  {
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                proxy_set_header Host $http_host;
                proxy_read_timeout 1m;
                proxy_connect_timeout 1m;

                proxy_pass http://127.0.0.1:<your http port>;
                proxy_redirect off;
        }

        access_log /var/log/nginx/<your domain>_access.log;
        error_log /var/log/nginx/<your domain>_error.log;
    }

Then run:

    $ ln -s /etc/nginx/sites-available/<your domain> /etc/nginx/sites-enabled/<your domain>
    $ service nginx restart
